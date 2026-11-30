pipeline {
  agent any

  options {
    timestamps()
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '10'))
  }

  triggers { pollSCM('H/2 * * * *') }

  environment {
    AWS_REGION  = 'ap-south-1'
    ECR_REPO    = 'devops-app'
    GITOPS_REPO = 'github.com/berlinjaish/devops-gitops.git'
  }

  stages {
    stage('Init') {
      steps {
        script {
          env.ACCOUNT_ID = sh(returnStdout: true,
            script: 'aws sts get-caller-identity --query Account --output text').trim()
          env.REGISTRY  = "${env.ACCOUNT_ID}.dkr.ecr.${env.AWS_REGION}.amazonaws.com"
          env.GIT_SHORT = sh(returnStdout: true, script: 'git rev-parse --short HEAD').trim()
          env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.GIT_SHORT}"
          env.APP_VERSION = readFile("VERSION").trim()
          echo "Image: ${env.REGISTRY}/${env.ECR_REPO}:${env.IMAGE_TAG}"
        }
      }
    }

    stage('Unit Tests') {
      steps {
        sh '''
          docker run --rm -e PYTHONDONTWRITEBYTECODE=1 -v "$PWD":/app -w /app python:3.12-slim \
            sh -c "pip install -q -r requirements.txt pytest && pytest -q -p no:cacheprovider"
        '''
      }
    }

    stage('Security Scan - Filesystem') {
      steps { sh 'trivy fs --no-progress --severity HIGH,CRITICAL --exit-code 1 .' }
    }

    stage('Build Image') {
      steps { sh 'docker build -t ${REGISTRY}/${ECR_REPO}:${IMAGE_TAG} .' }
    }

    stage('Security Scan - Image') {
      steps {
        // Fail the build on fixable critical vulnerabilities
        sh '''
          trivy image --no-progress --severity CRITICAL --ignore-unfixed --exit-code 1 \
            ${REGISTRY}/${ECR_REPO}:${IMAGE_TAG}
        '''
      }
    }

    stage('Push to ECR') {
      steps {
        sh '''
          aws ecr get-login-password --region ${AWS_REGION} | \
            docker login --username AWS --password-stdin ${REGISTRY}
          docker push ${REGISTRY}/${ECR_REPO}:${IMAGE_TAG}
        '''
      }
    }

    stage('Update GitOps Repo') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'github-creds',
            usernameVariable: 'GIT_USER', passwordVariable: 'GIT_TOKEN')]) {
          sh '''
            rm -rf gitops
            git clone https://${GIT_USER}:${GIT_TOKEN}@${GITOPS_REPO} gitops
            cd gitops
            sed -i "s|image: .*|image: ${REGISTRY}/${ECR_REPO}:${IMAGE_TAG}|" k8s/deployment.yaml
            sed -i '/name: APP_VERSION/{n;s/value:.*/value: "'${APP_VERSION}'"/;}' k8s/deployment.yaml
            git config user.email "jenkins@devops.local"
            git config user.name "jenkins-ci"
            git add k8s/deployment.yaml
            git commit -m "ci: deploy ${IMAGE_TAG}"
            git push origin main
          '''
        }
      }
    }
  }

  post {
    always {
      sh 'docker logout ${REGISTRY} || true; rm -rf gitops; docker image prune -f || true'
    }
    success { echo 'Done: Argo CD will deploy the new image.' }
    failure { echo 'Pipeline failed - check the failing stage log.' }
  }
}
