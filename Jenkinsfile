def jobName = env.JOB_NAME

pipeline {
    agent any

    environment {
        APP_PORT = '9090'
    }

    stages {ee
        stage('Build') {
            steps {
                echo "Job name: ${jobName}"
                sh 'mvn -B clean package -DskipTests'
            }
        }
        stage('Integration Test') {
            parallel {
                stage('Running Application') {
                    steps {
                        script {
                            try {
                                timeout(time: 60, unit: 'SECONDS') {
                                    dir('target') {
                                        sh 'java -jar contact.war'
                                    }
                                }
                            } catch (Exception e) {
                                echo "Application stopped: ${e}"
                                currentBuild.result = 'SUCCESS'
                            }
                        }
                    }
                }
                stage('Running Test') {
                    steps {
                        sleep time: 30, unit: 'SECONDS'
                        sh 'mvn -B test -Dtest=RestIT'
                    }
                }
            }
        }
    }
}
