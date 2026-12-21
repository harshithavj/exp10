pipeline{
  agent any
    environment{
      REGISTRY="localshost:5000"
      IMAGE_NAME="abh-app"
    }
  stages{
    stage('1.Chcekout Code'){
      steps{
        checkout scm
      }
    }
    stage('2.Application Build and Test'){
      steps{
        bat ' "C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" app.py'
      }
    }
    stage('3.Build and Tag Docker Image'){
      steps{
        bat """ "C:/Program Files/Docker/Docker/resources/bin/docker.exe" build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."""
      }
    }
    stage('4.Push Image to Registry'){
      steps{
        bat """ "C:/Program Files/Docker/Docker/resources/bin/docker.exe" push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"""
      }
    }
  }
  post{
    success{
      echo 'executed successfully! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is already available locally and in the registry'
    }
  }
}

        
