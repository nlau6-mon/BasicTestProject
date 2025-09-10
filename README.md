# ExampleTestProject

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git credentialsId: 'nlau6-mon', url: 'https://github.com/nlau6-mon/BasicTestProject.git'
            }
        }

        stage('Restore') {
            steps {
                bat 'dotnet restore'
            }
        }

        stage('Build') {
            steps {
                bat 'dotnet build --configuration Release'
            }
        }

        stage('Test') {
            steps {
                bat 'dotnet test --logger:trx'
                bat '"C:\\Program Files\\Jenkins\\trx2junit\\trx2junit.exe" "TestResults\\*.trx"'
            }
        }
        
        stage('Verify TestResults') {
            steps {
                bat 'if exist "TestResults" (echo Folder exists) else (echo MISSING: TestResults folder)'
                bat 'dir "TestResults"'
            }
}
    }

    post {
        always {
            junit 'TestResults/*.xml'
        }
    }
}
```
