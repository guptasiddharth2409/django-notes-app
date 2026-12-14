@Library("shared") _
pipeline {
    agent {label 'slave'}
    
    stages{
        
        stage('Hello') {
            steps{
                script{
                    hello()
                }
            }
        }
        stage('Code') {
            steps {
              script {
                clone('https://github.com/guptasiddharth2409/django-notes-app.git', 'main')
              }
            }
        }
        stage('Build') {
            steps{
                script{
                docker_build("notes-app","latest","guptasiddharth2409")
                }
            }
        }
        stage('test') {
            steps{
                echo "This is testing the code"
            }
        }
        stage('Push to DockerHub') {
            steps {
                script{
                    docker_push("notes-app","latest","siddharthgupta07")
                }
            }
        }
        stage('deploy') {
            steps{
                echo 'This is deploying the code'
                sh 'docker compose up -d'
            }
        }
    }
}
