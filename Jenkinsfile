
pipeline {
    agent any

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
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

        // ==========================================
        // TP6 : ARCHIVAGE DU JAR ET SHA-256
        // ==========================================

        stage('Archivage du JAR') {
            steps {
                sh '''
                    set -e

                    test -f target/reservations-1.0.0.jar

                    echo "SHA-256 du JAR :"

                    sha256sum target/reservations-1.0.0.jar \
                        > target/reservations-1.0.0.jar.sha256

                    cat target/reservations-1.0.0.jar.sha256
                '''

                archiveArtifacts(
                    artifacts: 'target/reservations-1.0.0.jar,target/reservations-1.0.0.jar.sha256',
                    fingerprint: true
                )

                stash(
                    name: 'jar-a-livrer',
                    includes: 'target/reservations-1.0.0.jar,target/reservations-1.0.0.jar.sha256'
                )
            }
        }

        // ==========================================
        // TP6 : APPROBATION HUMAINE
        // Uniquement pour la branche main
        // ==========================================

        stage('Approbation de livraison') {
            when {
                branch 'main'
            }

            steps {
                timeout(time: 2, unit: 'MINUTES') {
                    input(
                        message: 'Autorisez-vous la livraison du JAR ?',
                        ok: 'Approuver',
                        submitter: 'meryem_almoumi'
                    )
                }
            }
        }

        // ==========================================
        // TP6 : LIVRAISON LOCALE
        // ==========================================

        stage('Livraison locale') {
            when {
                branch 'main'
            }

            steps {
                unstash 'jar-a-livrer'

                sh '''
                    set -eu

                    JAR="target/reservations-1.0.0.jar"
                    PORT=18080

                    echo "Vérification SHA-256..."

                    sha256sum -c target/reservations-1.0.0.jar.sha256

                    echo "Démarrage de l'application sur le port $PORT..."

                    java -jar "$JAR" "$PORT" > application.log 2>&1 &
                    APP_PID=$!

                    cleanup() {
                        echo "Arrêt de l'application..."
                        kill "$APP_PID" 2>/dev/null || true
                        wait "$APP_PID" 2>/dev/null || true
                    }

                    trap cleanup EXIT

                    READY=0

                    for i in $(seq 1 15); do

                        if ! kill -0 "$APP_PID" 2>/dev/null; then
                            echo "L'application s'est arrêtée."
                            cat application.log
                            exit 1
                        fi

                        HTTP_CODE=$(curl -s -o health.txt -w "%{http_code}" \
                            "http://127.0.0.1:$PORT/health" || true)

                        if [ "$HTTP_CODE" = "200" ]; then
                            READY=1
                            break
                        fi

                        echo "Application en démarrage : tentative $i/15"
                        sleep 2
                    done

                    if [ "$READY" -ne 1 ]; then
                        echo "Échec du démarrage ou de la vérification HTTP."
                        cat application.log
                        exit 1
                    fi

                    echo "Statut HTTP : $HTTP_CODE"

                    echo "Contenu de /health :"
                    cat health.txt

                    grep -Fx "ok" health.txt

                    echo "Livraison locale validée !"
                '''
            }
        }
    }

    post {
        always {
            echo 'Exécution du pipeline terminée.'
        }

        success {
            echo 'Tests, Quality Gate et livraison réussis.'
        }

        failure {
            echo 'Une étape a échoué. Consulter les logs Jenkins.'
        }
    }
}


/*
========================================================
TP5 : COMPARAISON DES TESTS JDK 17 ET JDK 21
========================================================

pipeline {
    agent any

    options {
        skipDefaultCheckout()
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

                                junit testResults: '/target/surefire-reports/TEST-*.xml',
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

                                junit testResults: '/target/surefire-reports/TEST-*.xml',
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

                        junit testResults: '/target/surefire-reports/TEST-*.xml',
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

                        junit testResults: '/target/surefire-reports/TEST-*.xml',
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
}

========================================================
FIN DU TP5 COMMENTÉ
========================================================
*/
