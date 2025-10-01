pipeline {
  agent any
  stages {
    stage('Build') {
      parallel {
        stage('Build') {
          steps {
            echo 'hello world'
          }
        }

        stage('Build1') {
          steps {
            echo 'hello from redsup'
          }
        }

      }
    }

    stage('Test') {
      steps {
        echo 'usma'
      }
    }

    stage('Deploy') {
      steps {
        echo 'deploiement'
      }
    }

  }
}