pipeline {
    agent any

    tools {
        maven 'Maven3'
        jdk 'Java17'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Kage14nooi/tpjenkins.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Run App') {
            steps {
                sh 'mvn exec:java -Dexec.mainClass="tpjenkins.App"'
            }
        }
    }
}
