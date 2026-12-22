pipeline {
    agent any

    tools {
        // Must match the name configured in Manage Jenkins -> Tools
        nodejs 'NodeJS_20'  
    }

    environment {
        // Pull secret token from Jenkins Credentials
        API_TOKEN = credentials('GitPK')
    }

    stages {
        stage('Checkout') {
            steps {
                // Pull your collection.json and environment.json from Git
                git branch: 'main', url: 'https://github.com/PraveenK271/API-Repo'
            }
        }

        stage('Run Postman Tests') {
            steps {
                // Execute Newman using Windows batch (bat)
                bat '''
                    npm install newman newman-reporter-htmlextra
                    npx newman run qaLabs_Productsgit  ^
                    -e TST.environment.yaml ^
                    --env-var "authToken=%API_TOKEN%" ^
                    -r cli,junit,htmlextra ^
                    --reporter-junit-export results\\junit-report.xml ^
                    --reporter-htmlextra-export results\\html-report.html
                '''
            }
        }
    }

    post {
        always {
            // Parse XML results so Jenkins marks the build Failed/Unstable on test failure
            junit 'results/junit-report.xml'

            // Publish the visual HTML report
            publishHTML(target: [
                allowMissing: false,
                alwaysLinkToLastBuild: true,
                keepAll: true,
                reportDir: 'results',
                reportFiles: 'html-report.html',
                reportName: 'Newman API Report'
            ])
        }
    }
}
