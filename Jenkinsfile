pipeline {
    agent any

 
    def tomcat_path = "C:\\Program Files\\Apache Software Foundation\\Tomcat 10.1\\webapps"

    stages {

        // ===== FRONTEND BUILD =====
        stage('Build Frontend') {
            steps {              
                dir('frontend-jenkins') {
                    bat 'npm install'
                    bat 'npm run build'
                }
            }
        }

        // ===== FRONTEND DEPLOY =====
        stage('Deploy Frontend to Tomcat') {
            steps {
                bat """
                if exist "${tomcat_path}\\frontend-jenkins" (
                    rmdir /S /Q "${tomcat_path}\\frontend-jenkins"
                )
                mkdir "${tomcat_path}\\frontend-jenkins"
                xcopy /E /I /Y frontend-jenkins\\dist\\* "${tomcat_path}\\frontend-jenkins"
                """
            }
        }

        // ===== BACKEND BUILD =====
        stage('Build Backend') {
            steps {
                // Navigate into the backend project folder
                dir('backend-jenkins') {
                    // Use 'mvnw' if you have the Maven wrapper, otherwise 'mvn'
                    bat 'mvn clean package'
                }
            }
        }

        // ===== BACKEND DEPLOY =====
        stage('Deploy Backend to Tomcat') {
            steps {
                bat """
                if exist "${tomcat_path}\\backend-jenkins.war" (
                    del /Q "${tomcat_path}\\backend-jenkins.war"
                )
                if exist "${tomcat_path}\\backend-jenkins" (
                    rmdir /S /Q "${tomcat_path}\\backend-jenkins"
                )
                copy "backend-jenkins\\target\\backend-jenkins.war" "${tomcat_path}\\"
                """
            }
        }
    }

    post {
        success {
            echo 'Deployment Successful!'
        }
        failure {
            echo 'Pipeline Failed.'
        }
    }
}