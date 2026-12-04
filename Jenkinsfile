pipeline {
    agent none

    stages {
        stage('Distributed Build') {
            parallel {
                stage('Build on Agent 1') {
                    agent {
                        label 'agent01'
                    }
                    steps {
                        echo '===== BUILD RUNNING ON AGENT 1 ====='
                        sh '''
                            echo "Hostname:"
                            hostname
                            echo "User:"
                            whoami
                            echo "Date:"
                            date
                            sleep 15
                        '''
                    }
                }

                stage('Build on Agent 2') {
                    agent {
                        label 'agent02'
                    }
                    steps {
                        echo '===== BUILD RUNNING ON AGENT 2 ====='
                        sh '''
                            echo "Hostname:"
                            hostname
                            echo "User:"
                            whoami
                            echo "Date:"
                            date
                            sleep 15
                        '''
                    }
                }
            }
        }
    }
}
