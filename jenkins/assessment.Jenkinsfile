pipeline {
    agent { label 'linux-lab' }

    parameters {
        string(name: 'OWNER',defaultValue: '')
        string(name: 'APP_PORT',defaultValue: '')
    }

    stages{
       stage('Test'){
          steps{
                checkout scm
                echo "Owner: ${params.OWNER}"
                echo "Application Port: ${params.APP_PORT}"
                sh '''
                pwd
                ls -la
                '''
    }
    }
        stage('Checkout'){
            steps {
                checkout scm
              
                
                echo "Owner: ${params.OWNER}"
                echo "Application Port: ${params.APP_PORT}"
                sh 'pwd'
                sh 'ls -la'
          
            }
        }
    stage('Package'){
        steps{
        sh '''
        ARTIFACT="sre-lab-${OWNER}-${BUILD_NUMBER}.tar.gz"
        tar -czf "$ARTIFACT" app.py requirements.txt Dockerfile
        sha256sum "$ARTIFACT" > "$ARTIFACT.sha256"
        ls -lh "$ARTIFACT" "$ARTIFACT.sha256"
        tar -tzf "$ARTIFACT"
        cat "$ARTIFACT.sha256"
        sha256sum -c "$ARTIFACT.sha256"
        '''
        }
        }
    }
}
