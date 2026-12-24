pipeline {
    agent { label 'linux-lab' }

    parameters {
        string(name: 'OWNER',defaultValue: '')
        string(name: 'APP_PORT',defaultValue: '')
    }

    stage {
        stage('Checkout'){
            steps {
                sh '''
                checkout scm
                echo "Owner: ${params.OWNER}"
                echo "Application Port: ${params.APP_PORT}"
                sh 'pwd'
                sh 'ls -la'
                '''
            }
        }
    }
}