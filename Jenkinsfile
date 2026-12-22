pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        NAME   = 'shopcalc-86'
        PORT   = '8086'
        REG_NO = 'FA23-BSE-086'
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn -B clean compile'
            }
        }
        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/shopcalc.jar'
            }
        }
        stage('Docker Image') {
            steps {
                sh 'docker build -t $NAME:$BUILD_NUMBER .'
            }
        }
        stage('Approve') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: 'Deploy this build?'
                }
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f $NAME || true
                    docker run -d --name $NAME --restart unless-stopped -e REG_NO=$REG_NO -p $PORT:8080 $NAME:$BUILD_NUMBER
                '''
            }
        }
        stage('Smoke Test') {
            steps {
                sh '''
                    curl -fsS --retry 10 --retry-delay 2 --retry-all-errors http://localhost:$PORT/health
                    test "$(curl -fsS "http://localhost:$PORT/score?x=5")" = "43"
                    test "$(curl -fsS "http://localhost:$PORT/score?x=10")" = "78"
                '''
            }
        }
    }

    post {
        success {
            echo "SUCCESS: build ${env.BUILD_NUMBER} is deployed on port ${env.PORT}"
        }
        failure {
            echo "FAILURE: build ${env.BUILD_NUMBER} failed, check the stage logs"
        }
        always {
            sh 'docker image prune -af'
        }
    }
}
