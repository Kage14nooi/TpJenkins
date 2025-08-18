pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Kage14nooi/tpjenkins.git'
            }
        }

        stage('Build') {
            steps {
                // Utilise 'bat' pour Windows
                bat 'mvn clean compile'
            }
        }

        stage('Run App') {
            steps {
                bat 'mvn exec:java -Dexec.mainClass="tpjenkins.App"'
            }
        }
    }
}
