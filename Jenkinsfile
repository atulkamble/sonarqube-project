pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/atulkamble/sonarqube-project'
            }
        }

        stage('Check Python') {
            steps {
                sh '''
                    python3 --version

                    if ! python3 -m pip --version >/dev/null 2>&1; then
                        echo "pip is not installed"
                        exit 1
                    fi
                '''
            }
        }

        stage('Install Test Dependencies') {
            steps {
                sh '''
                    python3 -m pip install --user pytest pytest-cov
                '''
            }
        }

        stage('Run Tests and Coverage') {
            steps {
                sh '''
                    python3 -m pytest \
                    --cov=app \
                    --cov-report=xml

                    ls -l coverage.xml
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    sh '''
                        set +x
                        pysonar \
                          --sonar-host-url=http://54.196.206.14:9000 \
                          --sonar-token="$SONAR_TOKEN" \
                          --sonar-project-key=basic-python-project
                    '''
                }
            }
        }
    }
}
