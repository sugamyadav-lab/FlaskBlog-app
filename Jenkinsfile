pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: python
    image: python:3.12
    command: ['cat']
    tty: true
  - name: kaniko
    image: gcr.io/kaniko-project/executor:v1.23.2-debug
    command: ['cat']
    tty: true
  - name: trivy
    image: aquasec/trivy:latest
    command: ['cat']
    tty: true
  - name: git
    image: alpine/git:2.49.0
    command: ['cat']
    tty: true
'''
        }
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
    }

    environment {
        SONAR_SERVER      = 'SonarQube'
        SONAR_PROJECT_KEY = 'flaskBlog'
        APP_IMAGE         = 'sugam636/flask-blog'

        GITOPS_REPO       = 'sugamyadav-lab/flaskblog-infra.git'
        GITOPS_BRANCH     = 'main'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.SHORT_SHA = sh(script: "git rev-parse --short=7 HEAD", returnStdout: true).trim()
                    env.BRANCH_SAFE = env.BRANCH_NAME.replaceAll('[^A-Za-z0-9_.-]', '-')
                    env.IMAGE_TAG = "${env.BRANCH_SAFE}-${env.BUILD_NUMBER}-${env.SHORT_SHA}"
                }
            }
        }

        stage('PR validation: Build image tar') {
            when {
                changeRequest()
            }
            steps {
                container('kaniko') {
                    sh '''
                        mkdir -p "$WORKSPACE/out"
                        /kaniko/executor \
                          --context "dir://$WORKSPACE" \
                          --dockerfile "$WORKSPACE/Dockerfile" \
                          --destination "$APP_IMAGE:$IMAGE_TAG" \
                          --tar-path "$WORKSPACE/out/flaskblog-image.tar" \
                          --no-push
                    '''
                }
            }
        }

        stage('PR validation: Trivy scan') {
            when {
                changeRequest()
            }
            steps {
                container('trivy') {
                    sh '''
                        trivy image \
                          --input "$WORKSPACE/out/flaskblog-image.tar" \
                          --severity HIGH,CRITICAL \
                          --exit-code 1
                    '''
                }
            }
        }

        stage('SonarQube Analysis') {
            when {
                branch 'main'
            }
            steps {
                container('python') {
                    sh '''
                        python -m pip install --upgrade pip
                        pip install pysonar
                    '''

                    withSonarQubeEnv(installationName: 'SonarQube') {
                        sh '''
                            pysonar \
                              --sonar-host-url="$SONAR_HOST_URL" \
                              --sonar-token="$SONAR_AUTH_TOKEN" \
                              --sonar-project-key="$SONAR_PROJECT_KEY"
                        '''
                    }
                }
            }
        }

        stage('Quality Gate') {
            when {
                branch 'main'
            }
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build Image Tar') {
            when {
                branch 'main'
            }
            steps {
                container('kaniko') {
                    sh '''
                        mkdir -p "$WORKSPACE/out"
                        /kaniko/executor \
                          --context "dir://$WORKSPACE" \
                          --dockerfile "$WORKSPACE/Dockerfile" \
                          --destination "$APP_IMAGE:$IMAGE_TAG" \
                          --tar-path "$WORKSPACE/out/flaskblog-image.tar" \
                          --no-push
                    '''
                }
            }
        }

        stage('Trivy Scan') {
            when {
                branch 'main'
            }
            steps {
                container('trivy') {
                    sh '''
                        trivy image \
                          --input "$WORKSPACE/out/flaskblog-image.tar" \
                          --severity HIGH,CRITICAL \
                          --exit-code 1
                    '''
                }
            }
        }

        stage('Push Image to Docker Hub') {
            when {
                branch 'main'
            }
            steps {
                container('kaniko') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'dockerhub-creds',
                            usernameVariable: 'DOCKER_USER',
                            passwordVariable: 'DOCKER_PASS'
                        )
                    ]) {
                        sh '''
                            mkdir -p /kaniko/.docker
                            AUTH="$(printf "%s:%s" "$DOCKER_USER" "$DOCKER_PASS" | base64 | tr -d '\n')"
                            cat > /kaniko/.docker/config.json <<EOF
{"auths":{"https://index.docker.io/v1/":{"auth":"$AUTH"}}}
EOF

                            /kaniko/executor \
                              --context "dir://$WORKSPACE" \
                              --dockerfile "$WORKSPACE/Dockerfile" \
                              --destination "$APP_IMAGE:$IMAGE_TAG"
                        '''
                    }
                }
            }
        }

        stage('Update GitOps Repo') {
            when {
                branch 'main'
            }
            steps {
                container('git') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'github-new-account',
                            usernameVariable: 'GIT_USER',
                            passwordVariable: 'GIT_PAT'
                        )
                    ]) {
                        sh '''
                            rm -rf gitops
                            git clone https://${GIT_USER}:${GIT_PAT}@github.com/${GITOPS_REPO} gitops
                            cd gitops

                            sed -i "s|image: .*|image: ${APP_IMAGE}:${IMAGE_TAG}|g" deployment.yaml

                            git config user.name "jenkins-ci-bot"
                            git config user.email "jenkins-ci@yourcompany.com"
                            git add deployment.yaml
                            git commit -m "promote ${IMAGE_TAG}" || true
                            git push origin ${GITOPS_BRANCH}
                        '''
                    }
                }
            }
        }
    }
}
