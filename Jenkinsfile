pipeline {
    agent any

    tools {
        maven 'Maven3.9'   // nom que tu mets dans Jenkins pour Maven
        jdk 'jdk-17'       // nom exact pour JDK
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Kage14nooi/tpjenkins.git'
            }
        }

        stage('Build') {
            steps {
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
