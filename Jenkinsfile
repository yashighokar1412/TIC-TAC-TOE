pipeline {
    agent any
    environment {
        SONAR_HOME = tool "SonarQube-Scanner"
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/yashighokar1412/TIC-TAC-TOE.git'
            }
        }

        stage('Sonar Quality Check') {
            steps {
                withSonarQubeEnv(credentialsId: 'sonar-token', installationName: 'SonarQube-Scanner') {
                    sh "$SONAR_HOME/bin/sonar-scanner -Dsonar.projectName=tik-tak -Dsonar.projectKey=tik-tak"
                }
            }
        }
    }
}
