pipeline {
    agent any

    tools {
        jdk 'jdk21'
        maven 'maven'
    }

    stages {
        stage('Git Clone') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                dir('POV-JAVA') {
                    bat 'mvn clean install'
                }
            }
        }

        stage('Create Docker Image') {
            steps {
                dir('POV-JAVA') {
                    bat 'docker build -t tp30-pos:%BUILD_NUMBER% .'
                }
            }
        }

        stage('Run') {
            steps {
                dir('POV-JAVA') {
                    bat 'docker rm -f test-pos 2>NUL || ver >NUL\ndocker run --name test-pos -d -p 8585:8282 tp30-pos:%BUILD_NUMBER%'
                }
            }
        }
    }

    post {
        always {
            junit 'POV-JAVA/target/surefire-reports/*.xml'
            archiveArtifacts artifacts: 'POV-JAVA/target/*.jar', fingerprint: true
        }
    }
}
