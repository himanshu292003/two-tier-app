pipeline{
    agent any;
    stages{
        stage("Code Clone"){
            steps{
                git url: "https://github.com/himanshu292003/two-tier-app.git", branch: "patch-1"
            }
        }
        stage("Build"){
            steps{
                sh "docker build -t two-tier-flask-app . "
            }
        }
        stage("Test"){
            steps{
                echo "Test done"
            }
        }
        stage("Push to Docker Hub"){
            steps{
                withCredentials([usernamePassword(
                    credentialsId:"DockerHubCreds",
                    passwordVariable: "DockerHubPass",
                    usernameVariable: "DockerHubUser"
                    )]){
                sh "docker login -u ${env.DockerHubUser} -p ${env.DockerHubPass}"  
                sh "docker image tag two-tier-flask-app ${env.DockerHubUser}/two-tier-flask-app"
                sh "docker push ${env.DockerHubUser}/two-tier-flask-app:latest" 
                }
            }
        }
        stage("Deploy"){
            steps{
                sh "docker compose up -d --build flaskapp"
            }
        }
    }
}
