pipeline {
    agent any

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
                credentialsId: 'rds-credentials',
                usernameVariable: 'DB_USERNAME',
                passwordVariable: 'DB_PASSWORD'
            )
        ]) {
            withEnv([
                'DB_URL=jdbc:mysql://products-db.cx4sqyw2snhj.ap-south-1.rds.amazonaws.com:3306/vinodses_ecomn'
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

        stage('Docker Image push') {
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
