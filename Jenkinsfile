
/* pipeline {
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
*/

pipeline {
    agent any

    options {
        skipDefaultCheckout()
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        JDK17_IMAGE = 'maven:3.10.3-eclipse-temurin-17-noble'
        JDK21_IMAGE = 'maven:3.10.3-eclipse-temurin-21-noble'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm

                script {
                    env.SOURCE_COMMIT = sh(
                        script: 'git rev-parse HEAD',
                        returnStdout: true
                    ).trim()

                    echo "Commit testé : ${env.SOURCE_COMMIT}"
                    echo "Build : ${env.BUILD_NUMBER}"
                    echo "Job : ${env.JOB_NAME}"
                }

                stash(
                    name: 'source-code',
                    includes: '**/*',
                    excludes: '.git/**'
                )
            }
        }

        stage('Tests en parallèle') {
            steps {
                script {
                    def parallelStart = System.currentTimeMillis()

                    parallel(
                        'Tests JDK 17': {
                            ws("${env.WORKSPACE}@jdk17") {
                                deleteDir()
                                unstash 'source-code'

                                docker.image(env.JDK17_IMAGE).inside('--group-add 0') {
                                    sh '''
                                        echo "===== JDK 17 ====="
                                        java -version
                                        mvn -version

                                        start=$(date +%s)
                                        mvn -B clean verify
                                        end=$(date +%s)

                                        mkdir -p ci-results
                                        echo "JDK=17" > ci-results/jdk17.txt
                                        echo "DURATION_SECONDS=$((end-start))" >> ci-results/jdk17.txt
                                    '''
                                }

                                junit testResults: '**/target/surefire-reports/TEST-*.xml',
                                      allowEmptyResults: false

                                archiveArtifacts artifacts: 'ci-results/jdk17.txt'
                            }
                        },

                        'Tests JDK 21': {
                            ws("${env.WORKSPACE}@jdk21") {
                                deleteDir()
                                unstash 'source-code'

                                docker.image(env.JDK21_IMAGE).inside('--group-add 0') {
                                    sh '''
                                        echo "===== JDK 21 ====="
                                        java -version
                                        mvn -version

                                        start=$(date +%s)
                                        mvn -B clean verify
                                        end=$(date +%s)

                                        mkdir -p ci-results
                                        echo "JDK=21" > ci-results/jdk21.txt
                                        echo "DURATION_SECONDS=$((end-start))" >> ci-results/jdk21.txt
                                    '''
                                }

                                junit testResults: '**/target/surefire-reports/TEST-*.xml',
                                      allowEmptyResults: false

                                archiveArtifacts artifacts: 'ci-results/jdk21.txt'
                            }
                        }
                    )

                    env.PARALLEL_DURATION_SECONDS =
                        "${(System.currentTimeMillis() - parallelStart) / 1000.0}"

                    echo "Durée totale parallèle : ${env.PARALLEL_DURATION_SECONDS} secondes"
                }
            }
        }

        stage('Tests séquentiels JDK 17 puis JDK 21') {
            steps {
                script {
                    def sequentialStart = System.currentTimeMillis()

                    ws("${env.WORKSPACE}@sequential17") {
                        deleteDir()
                        unstash 'source-code'

                        docker.image(env.JDK17_IMAGE).inside('--group-add 0') {
                            sh '''
                                java -version
                                mvn -version
                                mvn -B clean verify
                            '''
                        }

                        junit testResults: '**/target/surefire-reports/TEST-*.xml',
                              allowEmptyResults: false
                    }

                    ws("${env.WORKSPACE}@sequential21") {
                        deleteDir()
                        unstash 'source-code'

                        docker.image(env.JDK21_IMAGE).inside('--group-add 0') {
                            sh '''
                                java -version
                                mvn -version
                                mvn -B clean verify
                            '''
                        }

                        junit testResults: '**/target/surefire-reports/TEST-*.xml',
                              allowEmptyResults: false
                    }

                    env.SEQUENTIAL_DURATION_SECONDS =
                        "${(System.currentTimeMillis() - sequentialStart) / 1000.0}"

                    echo "Durée totale séquentielle : ${env.SEQUENTIAL_DURATION_SECONDS} secondes"
                }
            }
        }

        stage('Bilan des exécutions') {
            steps {
                script {
                    def report = """
JOB=${env.JOB_NAME}
BUILD=${env.BUILD_NUMBER}
COMMIT=${env.SOURCE_COMMIT}
PARALLEL_DURATION_SECONDS=${env.PARALLEL_DURATION_SECONDS}
SEQUENTIAL_DURATION_SECONDS=${env.SEQUENTIAL_DURATION_SECONDS}
"""

                    writeFile(
                        file: 'comparison-report.txt',
                        text: report
                    )

                    echo report
                }

                archiveArtifacts artifacts: 'comparison-report.txt'
            }
        }
    }

    post {
        always {
            echo 'Execution du TP5 terminee.'
        }

        success {
            echo 'Les tests JDK 17 et JDK 21 ont reussi.'
        }

        failure {
            echo 'Une execution a echoue. Consulter les logs Jenkins.'
        }
    }
}
