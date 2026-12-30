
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
                timeout(time: 30, unit: 'MINUTES') {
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


