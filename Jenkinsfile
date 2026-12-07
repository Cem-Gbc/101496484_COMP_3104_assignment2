pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Hello') {
            steps {
                echo 'COMP3104 Assignment 2 - Jenkins on vm1-jenkins'
                sh 'cat hello.txt'
            }
        }
        stage('Docker') {
            steps {
                sh 'docker --version'
            }
        }
    }
}
