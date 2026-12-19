pipeline{
	agent any
	stages{
		stage('fetch code'){
			steps{
				git branch:'main' url:'https://github.com/AkshatGarg1234/project3.git'
			}
		}
		stage("Build Docker Image"){
			steps{
				sh 'docker build -t akshat471/project3:${BUILD_NUMBER} .'
			}
		}
		stage('login docker'){
			steps{
				script{
				withCredentials([usernamePassword(credentialsId: 'docker_cred', passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
                       			 sh 'echo "${DOCKER_PASSWORD}" | docker login -u "${DOCKER_USERNAME}" --password-stdin'
                   		 	}	
				}
			}
		}
		stage("Push image to minikube"){
			steps{
			sh 'docker push akshat471/project3:${BUILD_NUMBER}'
			}
		}
		stage("Update Image"){
			steps{
			   sh 'kubectl set image deployment proj3 httpd=akshat471/project3:${BUILD_NUMBER}'
			}
		}
	}
}
