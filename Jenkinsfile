pipeline {
	agent any
	
	tools {
		maven '3.9.11'
	}

	stages {

		stage('Checkout Source Code') {
			steps {
				git branch: 'main', url: 'https://github.com/mruthiks1/my-gs-spring-boot.git'
			}
		}

		stage('Build') {
			steps {
				bat 'mvnw.cmd clean package -DskipTests'
			}
		}
		
		stage('Archive Artifacts') {
			steps {
				archiveArtifacts artifacts: "target/*.jar', fingerprint: true
			}
		}
	}
}
