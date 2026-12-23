pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    environment {
        AWS_REGION    = 'ap-south-1'
        ECR_REGISTRY  = '669825396157.dkr.ecr.ap-south-1.amazonaws.com'
        IMAGE_REPO    = "${ECR_REGISTRY}/sample-app"
        TRIVY_IMAGE   = 'aquasec/trivy:0.77.0'
        VALUES_FILE   = 'helm/sample-app/values.yaml'
        DOCKER_CONFIG = "${WORKSPACE}/.docker"
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    def scmVars = checkout scm
                    env.IMAGE_TAG = "${env.BUILD_NUMBER}-${scmVars.GIT_COMMIT.take(7)}"
                    def branch = env.BRANCH_NAME ?: scmVars.GIT_BRANCH
                    env.IS_MAIN = (branch in ['main', 'origin/main']).toString()
                    def message = sh(script: 'git log -1 --pretty=%B', returnStdout: true)
                    env.SKIP_CI = message.contains('[skip ci]').toString()
                }
            }
        }

        stage('CI/CD') {
            when { expression { env.SKIP_CI != 'true' } }
            stages {
                stage('Install and Test') {
                    steps {
                        dir('app') {
                            sh 'npm ci'
                            sh 'npm run lint --if-present'
                            sh 'npm test --if-present'
                        }
                    }
                }

                stage('SonarQube Analysis') {
                    steps {
                        withSonarQubeEnv('SonarQube') {
                            withEnv(["SCANNER_HOME=${tool 'SonarScanner'}"]) {
                                sh '''
                                    "$SCANNER_HOME/bin/sonar-scanner" \
                                      -Dsonar.projectKey=sample-app \
                                      -Dsonar.sources=app \
                                      -Dsonar.exclusions="**/node_modules/**"
                                '''
                            }
                        }
                    }
                }

                stage('Quality Gate') {
                    steps {
                        timeout(time: 10, unit: 'MINUTES') {
                            waitForQualityGate abortPipeline: true
                        }
                    }
                }

                stage('Build Image') {
                    steps {
                        sh 'docker build --pull -t "$IMAGE_REPO:$IMAGE_TAG" ./app'
                    }
                }

                stage('Trivy Scan') {
                    steps {
                        sh '''
                            docker run --rm \
                              -v /var/run/docker.sock:/var/run/docker.sock \
                              -v trivy-cache:/root/.cache/trivy \
                              "$TRIVY_IMAGE" image \
                              --severity HIGH,CRITICAL \
                              --ignore-unfixed \
                              --exit-code 1 \
                              "$IMAGE_REPO:$IMAGE_TAG"
                        '''
                    }
                }

                stage('Push to ECR') {
                    when { expression { env.IS_MAIN == 'true' } }
                    steps {
                        sh '''
                            aws ecr get-login-password --region "$AWS_REGION" |
                              docker login --username AWS --password-stdin "$ECR_REGISTRY"
                            docker push "$IMAGE_REPO:$IMAGE_TAG"
                        '''
                    }
                }

                stage('Update Helm Values') {
                    when { expression { env.IS_MAIN == 'true' } }
                    steps {
                        withCredentials([usernamePassword(
                            credentialsId: 'github-token',
                            usernameVariable: 'GIT_USERNAME',
                            passwordVariable: 'GIT_TOKEN'
                        )]) {
                            sh '''
                                set -eu
                                git_auth() {
                                    git -c credential.helper= \
                                        -c credential.helper='!f() { echo "username=$GIT_USERNAME"; echo "password=$GIT_TOKEN"; }; f' \
                                        "$@"
                                }
                                git_auth fetch origin main
                                git checkout --detach FETCH_HEAD
                                sed -i -E '/^image:/,/^[^ #]/ s/^(  tag:).*/\\1 "'"$IMAGE_TAG"'"/' "$VALUES_FILE"
                                grep -q "^  tag: \\"$IMAGE_TAG\\"" "$VALUES_FILE"
                                git config user.name "Jenkins"
                                git config user.email "jenkins@localhost"
                                git add "$VALUES_FILE"
                                git commit -m "Update sample-app image to $IMAGE_TAG [skip ci]"
                                git_auth push origin HEAD:main
                            '''
                        }
                    }
                }
            }
        }
    }

    post {
        success { echo "Pipeline succeeded: ${env.IMAGE_TAG}" }
        failure { echo 'Pipeline failed. Check the stage logs above.' }
        always {
            sh 'docker logout "$ECR_REGISTRY" || true'
            sh 'docker rmi "$IMAGE_REPO:$IMAGE_TAG" || true'
            deleteDir()
        }
    }
}
