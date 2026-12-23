pipeline {
  agent any 
  
  stages {
    
    stage('Checkout') {
      
      step {
        checkout scm
      }
    }
    
    stage('Build') {
      step{
        echo 'Compining'
        bat 'Javac App.java AppTest.java'
      }
    }
    stage('Test') {
      step {
        echo 'testing'
        bat 'java -cp . AppTest'
            }
        }

        stage('Run Application') {
            steps {
                echo 'Running Java application'
               bat 'java -cp . App'
            }
        }
  }
  post {
        success {
            echo 'CI Pipeline completed successfully'
        }

        failure {
            echo 'CI Pipeline failed'
        }
    }
}
    
