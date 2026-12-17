
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Jenkins pipeline started!'
                checkout scm
            }
        }

        stage('Check Ansible') {
            steps {
                sh 'ansible --version'
            }
        }

        stage('Validate Playbook') {
            steps {
                sh 'ansible-playbook first-playbook.yml --syntax-check'
            }
        }
    }
}

