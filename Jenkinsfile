pipeline {
    agent any

    stages {
        // The 'Clone' happens automatically here behind the scenes
        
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
