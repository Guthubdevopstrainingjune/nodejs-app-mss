node{

stage('CheckOutCode') {
    git branch: 'master',
        url: 'https://github.com/Guthubdevopstrainingjune/nodejs-app-mss.git'
}

stage('Build'){
nodejs(nodeJSInstallationName: 'nodejs22.40.0'){
sh "npm install"
}
}

stage('BuildDockerImage') {
sh """
    docker build -t nodejs-app:${BUILD_NUMBER} .
    """
}  

stage('PushToDockerHub') {
    withCredentials([usernamePassword(
        credentialsId: 'dockerhub-creds',
        usernameVariable: 'DOCKER_USER',
        passwordVariable: 'DOCKER_TOKEN'
    )]) {
        sh '''
            echo "$DOCKER_TOKEN" | docker login \
                -u "$DOCKER_USER" --password-stdin

            docker tag nodejs-app:${BUILD_NUMBER} \
                "$DOCKER_USER/requestdocker:${BUILD_NUMBER}"

            docker push "$DOCKER_USER/requestdocker:${BUILD_NUMBER}"

            docker logout
        '''
    }
}

stage('TestSSH') {
    sshagent(credentials: ['deploy-server-ssh']) {
        sh '''
            echo "Checking SSH agent..."

            ssh-add -l

            echo "Testing deployment server connection..."

            ssh -vvv \
                -o StrictHostKeyChecking=yes \
                ubuntu@172.31.15.76 \
                "whoami"
        '''
    }
}
    
/*
stage('ExecuteSonarQubeReport'){
nodejs(nodeJSInstallationName: 'nodejs22.40.0'){
sh "npm run sonar"
}
}
*/
    
/*
stage('UploadArtifactsIntoNexus'){
sh "npm publish"
}
*/
/*
stage('RunNodeJsApp'){
sh "npm start"
}
*/
}

