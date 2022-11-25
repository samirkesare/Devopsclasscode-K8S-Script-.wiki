pipeline{
    tools{
        jdk 'myjava'
        maven 'mymaven'
    }
	agent any
      stages{
           stage('Checkout'){
	    
               steps{
		 echo 'cloning..'
                 git 'https://github.com/samirkesare/DevOpsClassCodes.git'
              }
          }
          stage('Compile'){
             
              steps{
                  echo 'compiling..'
                  sh 'mvn compile'
	      }
          }
          stage('CodeReview'){
		  
              steps{
		    
		  echo 'codeReview'
                  sh 'mvn pmd:pmd'
              }
          }
           stage('UnitTest'){
		  
              steps{
	         echo 'Testing'
                  sh 'mvn test'
              }
               post {
               success {
                   junit 'target/surefire-reports/*.xml'
               }
           }	
          }
           stage('MetricCheck'){
              
              steps{
                  sh 'mvn cobertura:cobertura -Dcobertura.report.format=xml'
              }
              
          }
          stage('Package'){
		  
              steps{
		  
                  sh 'mvn package'
              }
          }
	      stage('docker build'){
		  
              steps{
		  
                  sh '''
                  #!/bin/bash
                  cp -r /var/lib/jenkins/workspace/k8s-pipeline/target/addressbook.war /var/lib/jenkins/workspace/k8s-pipeline
                  docker build -t tomcatapp2 .
                  docker tag tomcatapp2 7720001490/myrepo:tomcatapp2
                  rm -rf addressbook.war
                  '''
                  
                  
                 
                 
                  
             }
	      }
		  stage('docker login'){
		      steps{
          
          withCredentials([string(credentialsId: 'DOCKER_HUB_CREDENTIALS', variable: 'PASSWORD')]) {
                  sh 'docker login -u 7720001490 -p Rashmika@pushpa'       
              }
		  }
	    }
	    stage('docker push'){
		  
              steps{
		  
                  sh 'docker image push 7720001490/myrepo:tomcatapp2'
              }
          } 
        stage('kubernetes deployment '){
		  
              steps{
		  
                  sh 'kubectl apply -f deployment.yml'
      }
}
}
}

