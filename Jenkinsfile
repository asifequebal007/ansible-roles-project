
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out Ansible project'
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

        stage('Deploy Apache and MySQL') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'ansible-vault-password',
                        variable: 'VAULT_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x

                        VAULT_FILE=$(mktemp)
                        trap 'rm -f "$VAULT_FILE"' EXIT

                        chmod 600 "$VAULT_FILE"
                        printf '%s' "$VAULT_PASSWORD" > "$VAULT_FILE"

                        ansible-playbook first-playbook.yml \
                            --vault-password-file "$VAULT_FILE"
                    '''
                }
            }
        }
    }
}

