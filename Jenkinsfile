pipeline {
    agent any

    stages {
        stage('Clone Code') {
            steps {
                git 'https://github.com/abhishek765/java_jenkins.git'
            }
        }

        stage('Compile') {
            steps {
                sh 'javac HelloWorld.java'
            }
        }

        stage('Run') {
            steps {
                sh 'java HelloWorld'
            }
        }
    }
}

