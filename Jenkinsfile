pipeline {
    agent any
    stages {
        stage('Clonage') {
            steps {
                git branch: 'main', credentialsId: 'github-token', url: 'https://github.com/Salma-ELQADI/mon_projet_devsecops.git'
            }
        }
        stage('Setup') {
            steps {
                sh '''
                python3 -m venv venv
                venv/bin/pip install --upgrade pip
                venv/bin/pip install -r requirements.txt
                '''
            }
        }
        stage('Tests unitaires') {
            steps {
                sh 'venv/bin/pytest tests/'
            }
        }
        stage('SAST - Bandit') {
            steps {
                sh 'venv/bin/bandit -r src/ -ll'
            }
        }
        stage('Secrets Scan - Gitleaks') {
            steps {
                sh 'gitleaks detect -s . -v'
            }
        }
        stage('Docker Build + Scan') {
            steps {
                sh '''
                docker build -t mon_app:latest .
                trivy image --scanners vuln --severity HIGH,CRITICAL --timeout 20m mon_app:latest
                '''
            }
        }
        stage('DAST - OWASP ZAP') {
            steps {
                sh '''
                venv/bin/python src/app.py &
                sleep 5
                chmod 777 .
                docker run --rm --network host -v $(pwd):/zap/wrk:rw ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t http://localhost:5000 -I -r rapport_zap.html
                pkill -f src/app.py || true
                '''
            }
        }
        stage('Clean') {
            steps {
                sh 'rm -rf venv'
            }
        }
    }
    post {
        success { echo "Pipeline DevSecOps réussi" }
        failure { echo "Pipeline échoué - faille détectée" }
    }
}
