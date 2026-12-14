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

