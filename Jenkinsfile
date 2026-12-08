pipeline {
    agent any

    tools {
        maven "Maven"
    }

    stages {

        stage('Git Clone') {
            steps {
                git branch: 'main',
                url: 'https://github.com/abhiramia05/01_products_api.git'
            }
        }

        stage('Maven Build') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'rds-db',
                usernameVariable: 'DB_USERNAME',
                passwordVariable: 'DB_PASSWORD'
            )
        ]) {
            sh '''
                if [ -n "$DB_USERNAME" ]; then
                    echo "DB_USERNAME is set"
                else
                    echo "DB_USERNAME is EMPTY"
                fi

                if [ -n "$DB_PASSWORD" ]; then
                    echo "DB_PASSWORD is set"
                else
                    echo "DB_PASSWORD is EMPTY"
                fi

                mvn clean package
            '''
        }
    }
}

        stage('Docker Image') {
            steps {
                sh 'docker build -t abhiramianil146/products_api:latest .'
            }
        }

        stage('Docker Image Push') {
            steps {
                withCredentials([
                    string(credentialsId: 'docker_pwd', variable: 'docker_pwd')
                ]) {
                    sh '''
                        echo "$docker_pwd" | docker login -u abhiramianil146 --password-stdin
                        docker push abhiramianil146/products_api:latest
                    '''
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
