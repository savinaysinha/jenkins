pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh 'echo "Build is in progress"'
      }
    }

    stage('Deploy to Test Env') {
      steps {
        sh 'echo "Deploying to Test Environment"'
      }
    }

    stage('Deploy To Prod Env') {
      steps {
        sh 'echo "Deploying to Prod Env"'
      }
    }

  }
}