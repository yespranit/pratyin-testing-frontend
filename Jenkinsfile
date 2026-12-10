
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/yespranit/pratyin-testing-frontend.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Frontend Build') {
            steps {
                bat 'npm run build'
            }
        }

        stage('Deploy Frontend') {
            steps {
                powershell '''
                    $ErrorActionPreference = "Stop"

                    $distDir = Join-Path $env:WORKSPACE "dist"
                    $deployDir = "C:\Users\pranit.t\Downloads\pratyin-testing-frontend\frontend-deploy"

                    Write-Host "Checking frontend build..."

                    if (!(Test-Path "$distDir\\index.html")) {
                        throw "Frontend build output not found!"
                    }

                    Write-Host "Creating deployment directory..."

                    New-Item -ItemType Directory -Force -Path $deployDir | Out-Null

                    Write-Host "Copying production build..."

                    Get-ChildItem -Path $deployDir -Force |
                        Remove-Item -Recurse -Force

                    Copy-Item -Path "$distDir\\*" `
                        -Destination $deployDir `
                        -Recurse -Force

                    if (!(Test-Path "$deployDir\\index.html")) {
                        throw "Frontend index.html deployment failed!"
                    }

                    Write-Host "Frontend files deployed successfully!"

                    Write-Host "Checking Nginx..."

                    $response = Invoke-WebRequest `
                        -Uri "http://localhost" `
                        -UseBasicParsing `
                        -TimeoutSec 10

                    if ($response.StatusCode -ne 200) {
                        throw "Nginx frontend health check failed!"
                    }

                    Write-Host "Nginx HTTP Status: $($response.StatusCode)"
                    Write-Host "Frontend deployment successful!"
                '''
            }
        }
    }

    post {
        success {
            echo 'Frontend CI/CD Successful!'
            echo 'Frontend URL: http://localhost'
        }

        failure {
            echo 'Frontend CI/CD Failed! Check Console Output.'
        }
    }
}

