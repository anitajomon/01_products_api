pipeline {
    agent any
    
    tools {
          jdk 'JDK17'
          maven 'Maven3'
    }

    stages {
        stage('Maven Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Docker Image') {
            steps {
                sh 'docker build -t anitajomon/products_api:latest .'
            }
        }

        stage('Docker Image Push') {
            steps {
                withCredentials([string(credentialsId: 'docker_pwd', variable: 'docker_pwd')]) {
                    sh 'echo "$docker_pwd" | docker login -u anitajomon --password-stdin'
                    sh 'docker push anitajomon/products_api:latest'
                }
            }
        }

        stage('K8s Deployment') {
            steps {
                sh 'kubectl apply -f Deployment.yml'
            }
        }
    }
}
