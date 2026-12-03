pipeline {
    agent any

    tools {
        maven "Maven-3.9.9"
    }

    stages {

        stage('Git Clone') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/suffixscope/01_products_api.git'
            }
        }

        stage('Maven Build and Test') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'rds-credentials',
                        usernameVariable: 'DB_USERNAME',
                        passwordVariable: 'DB_PASSWORD'
                    )
                ]) {
                    withEnv([
                        'DB_URL=jdbc:mysql://products-db.cx4sqyw2snhj.ap-south-1.rds.amazonaws.com:3306/YOUR_DATABASE_NAME'
                    ]) {
                        sh 'mvn clean package'
                    }
                }
            }
        }

        stage('Docker Image') {
            steps {
                sh 'docker build -t suffixscope/products_api .'
            }
        }

        stage('Docker Image Push') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'docker_pwd',
                        variable: 'docker_pwd'
                    )
                ]) {
                    sh 'echo "$docker_pwd" | docker login -u suffixscope --password-stdin'
                    sh 'docker push suffixscope/products_api'
                }
            }
        }

        stage('Kubernetes Deployment') {
            steps {
                sh 'kubectl apply -f Deployment.yml'
            }
        }
    }
}
