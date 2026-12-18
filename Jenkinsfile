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


stage('DeployToServer') {
    withCredentials([
        usernamePassword(
            credentialsId: 'dockerhub-creds',
            usernameVariable: 'DOCKER_USER',
            passwordVariable: 'DOCKER_TOKEN'
        )
    ]) {
        sshagent(credentials: ['deploy-server-ssh']) {
            sh '''
                set -e

                IMAGE="$DOCKER_USER/requestdocker:$BUILD_NUMBER"

                echo "Deploying image: $IMAGE"

                printf '%s' "$DOCKER_TOKEN" | ssh \
                    -o StrictHostKeyChecking=yes \
                    ubuntu@172.31.15.76 \
                    "docker login -u '$DOCKER_USER' --password-stdin &&
                     docker pull '$IMAGE' &&
                     (docker rm -f nodejs-app || true) &&
                     docker run -d \
                        --name nodejs-app \
                        --restart unless-stopped \
                        -p 9981:9981 \
                        '$IMAGE' &&
                     docker logout"
            '''
        }
    }
}


stage('VerifyDeployment') {
    sshagent(credentials: ['deploy-server-ssh']) {
        sh '''
            echo "Checking application health..."

            ssh -o StrictHostKeyChecking=yes \
                ubuntu@172.31.15.76 '
                    for i in $(seq 1 10); do
                        if curl -fsS http://localhost:9981/ >/dev/null; then
                            echo "Application is healthy!"
                            exit 0
                        fi

                        echo "Application not ready. Retrying..."
                        sleep 5
                    done

                    echo "Health check failed!"
                    exit 1
                '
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

