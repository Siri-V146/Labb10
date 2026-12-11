pipeline{
  agent any
  
  environment{
    REGISTRY = "localhost:5000"
    IMAGE_NAME = "abh-app"
  }
  
  stages{
    stage('1. Checkout Code'){
      steps{
        checkout scm
      }
    }
          
    stage('2. Application build and test'){
      steps{
        bat 'C:\\Users\\Ganesha\\AppData\\Local\\Programs\\Python\\Python314\\python.exe'
      }
    }
          
    stage('3. Build and tag docker image'){
      steps{
        bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
      }
    }
          
    stage('4. Push image to docker'){
      steps{
        bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
        bat "docker push ${REGISTRY}/${IMAGE_NAME}:latest"
      }
   }  
}
post{
  success{
    echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in registry."
  }
}
}         
