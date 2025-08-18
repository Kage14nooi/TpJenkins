pipeline {
    agent any
    tools {
        maven 'apache-maven-3.9.11' // Nom exact défini dans Jenkins pour Maven
        jdk 'jdk-17'                 // Si tu as configuré un JDK dans Jenkins, sinon optionnel
    }
    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/Kage14nooi/tpjenkins.git'
            }
        }
        stage('Build') {
            steps {
                bat 'mvn clean compile'
            }
        }
        stage('Run App') {
            steps {
                bat 'echo Run your app here' // Remplace par ta commande réelle pour lancer l’app
            }
        }
    }
}
