pipeline {
    agent any

    environment {
        IMAGE = 'products-api'
        CONTAINER = 'products-api'
    }

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/abhiramia05/01_products_api.git'
            }
        }

        stage('Maven Build') {
    steps {
        withCredentials([
            string(
                credentialsId: 'rds_db_password',
                variable: 'RDS_DB_PASSWORD'
            )
        ]) {
            sh '''
                export SPRING_DATASOURCE_PASSWORD="$RDS_DB_PASSWORD"
                mvn -B clean package
            '''
        }
    }
}

        stage('Docker Build') {
            steps {
                sh 'docker build -t ${IMAGE}:${BUILD_NUMBER} .'
            }
        }

        stage('Docker Deploy') {
            steps {
                withCredentials([
                    string(credentialsId: 'rds_db_password',
                           variable: 'RDS_DB_PASSWORD')
                ]) {
                    sh '''
                        docker rm -f ${CONTAINER} || true

                        docker run -d \
                        --name ${CONTAINER} \
                        --restart unless-stopped \
                        -p 8080:8080 \
                        -e SPRING_DATASOURCE_PASSWORD="$RDS_DB_PASSWORD" \
                        ${IMAGE}:${BUILD_NUMBER}
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    sleep 20
                    docker ps
                    docker logs --tail 40 ${CONTAINER}
                '''
            }
        }
    }
}
