
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    options {
        disableConcurrentBuilds()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading latest application from GitHub'
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                echo 'Checking application files'

                sh '''
                    test -f index.html
                    test -f style.css
                    echo "Application files found"
                '''
            }
        }

        stage('Prepare Deployment') {
            steps {
                echo 'Preparing website for deployment'

                sh '''
                    sed "s/__BUILD_NUMBER__/${BUILD_NUMBER}/g" \
                    index.html > index.html.deploy

                    test -s index.html.deploy
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying website to Nginx directory'

                sh '''
                    rsync -av \
                    index.html.deploy /var/www/jenkins-live-demo/index.html.tmp

                    rsync -av \
                    style.css /var/www/jenkins-live-demo/style.css

                    mv /var/www/jenkins-live-demo/index.html.tmp \
                    /var/www/jenkins-live-demo/index.html

                    chmod 644 /var/www/jenkins-live-demo/index.html
                    chmod 644 /var/www/jenkins-live-demo/style.css
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Checking live application'

                sh '''
                    sleep 2

                    curl -f http://localhost/ \
                    -o /tmp/jenkins-live-test.html

                    grep -q "Deployed Build:" \
                    /tmp/jenkins-live-test.html

                    echo "Website deployment verified"
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Website deployed successfully'
        }

        failure {
            echo 'FAILURE: Website deployment failed'
        }

        always {
            echo 'Jenkins pipeline execution completed'
        }
    }
}
