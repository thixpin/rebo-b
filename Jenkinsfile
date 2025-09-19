// Jenkinsfile to clone a C++ project, generate Doxygen docs, parse warnings, and archive results.

pipeline {
    agent any

    environment {
        // Replace with your repository URLs
        REPOA_URL = 'https://github.com/thixpin/grpc.git'
        REPOA_BRANCH = 'master'
        REPOC_URL = 'https://github.com/thixpin/doxygen-log-parser.git'
        REPOC_BRANCH = 'master'
        WARN_LOG_FILE = 'doxygen_warnings.log'
        CSV_OUT_FILE = 'warnings.csv'
    }

    stages {
        stage('Clone Source Code') {
            steps {
                echo "Cloning repository: ${REPO_A_URL}"
                git url: "${REPOA_URL}", branch: "${REPOA_BRANCH}"
            }
        }

        stage('Generate & Modify Doxygen Config') {
            steps {
                echo 'Generating and configuring Doxyfile...'
                sh 'doxygen -g Doxyfile'
                
                // Configure input, HTML output, and warnings log
                sh 'sed -i "s|INPUT                  =|INPUT                        = src|" Doxyfile'
                sh 'sed -i "s|GENERATE_HTML          = YES|GENERATE_HTML            = YES|" Doxyfile'
                sh 'sed -i "s|GENERATE_LATEX         = YES|GENERATE_LATEX           = NO|" Doxyfile'
                sh 'sed -i "s|WARN_IF_UNDOCUMENTED   = YES|WARN_IF_UNDOCUMENTED     = YES|" Doxyfile'
                sh "sed -i 's|WARN_LOGFILE           =|WARN_LOGFILE                 = ${WARN_LOG_FILE}|' Doxyfile"
            }
        }

        stage('Run Doxygen') {
            steps {
                echo 'Running Doxygen to generate documentation and warnings log...'
                sh 'doxygen Doxyfile'
            }
        }
        
        stage('Parse Doxygen Warnings') {
            steps {
                dir('parser') {
                    echo "Cloning the log parser repository: ${REPOC_URL}"
                    git url: "${REPOC_URL}", branch: "${REPOC_BRANCH}"
                    
                    echo "Checking for Python dependencies..."
                    sh 'if [ -f requirements.txt ]; then pip install -r requirements.txt; fi'

                    echo "Running log parser script..."
                    // The script is in the 'parser' subdir, but the log is in the parent ws
                    sh "python3 log_parser.py ../${WARN_LOG_FILE} > ../${CSV_OUT_FILE}"
                }
            }
        }

        stage('Archive Artifacts') {
            steps {
                echo 'Compressing HTML output and archiving...'
                sh 'tar -czvf doc.tar.gz html'
                
                archiveArtifacts artifacts: "doc.tar.gz, ${CSV_OUT_FILE}", fingerprint: true
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}