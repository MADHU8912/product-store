pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/YOUR_USERNAME/product-store.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t product-store:latest .'
            }
        }

        stage('Stop Old Container') {
            steps {
                bat 'docker stop product-store-container || exit /b 0'
                bat 'docker rm product-store-container || exit /b 0'
            }
        }

        stage('Run New Container') {
            steps {
                bat 'docker run -d -p 8080:80 --name product-store-container product-store:latest'
            }
        }
    }
}