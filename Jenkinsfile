
pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Vérification Maven') {
            steps {
                sh 'mvn -B clean verify'
            }

            post {
                always {
                    junit 'target/surefire-reports/TEST-*.xml'
                }

                success {
                    recordCoverage(
                        tools: [[
                            parser: 'JACOCO',
                            pattern: 'target/site/jacoco/jacoco.xml'
                        ]],
                        qualityGates: []
                    )
                }
            }
        }

        stage('Analyse SonarQube') {
            steps {
                sh '''
                    test -d target/classes
                    test -f target/site/jacoco/jacoco.xml
                '''

                withSonarQubeEnv('SonarQube') {
                    sh '''
                        mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:5.2.0.4988:sonar \
                        -Dsonar.projectKey=reservation_systeme \
                        -Dsonar.java.binaries=target/classes \
                        -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Livraison ') {
            steps {
                echo 'Quality Gate validé : livraison autorisée !'
            }
        }
    }
}
