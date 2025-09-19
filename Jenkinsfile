// Jenkinsfile to clone a repo, generate Doxygen docs, and archive them
pipeline {
    agent any 

    options {
        timestamps()
        skipDefaultCheckout true
    }

    environment {
        REPOA_URL = 'https://github.com/thixpin/grpc' // or use credentials if private
        REPOA_BRANCH = 'master'
    }

    stages {
        stage('Clone RepoA') {
            steps {
                git url: "${REPOA_URL}", branch: "${REPOA_BRANCH}"
            }
        }
        
        stage('Generate Doxygen Config') {
            steps {
                sh 'doxygen -g Doxyfile_B'
            }
        }
        
        stage('Adjust Doxygen Config') {
            steps {
                // 1. Set folder “src” as INPUT
                // 2. set only HTML output
                sh 'sed -i "s|\\(INPUT *= \\).*|INPUT = src|g" Doxyfile_B'
                sh 'sed -i "s|\\(GENERATE_HTML *= \\).*|GENERATE_HTML = YES|g" Doxyfile_B'
                sh 'sed -i "s|\\(GENERATE_LATEX *= \\).*|GENERATE_LATEX = NO|g" Doxyfile_B'
                sh 'sed -i "s|\\(GENERATE_RTF *= \\).*|GENERATE_RTF = NO|g" Doxygen_B'
                sh 'sed -i "s|\\(GENERATE_MAN *= \\).*|GENERATE_MAN = NO|g" Doxyfile_B'
                sh 'sed -i "s|\\(GENERATE_XML *= \\).*|GENERATE_XML = NO|g" Doxyfile_B'
            }
        }
        
        stage('Run Doxygen') {
            steps {
                sh 'doxygen Doxyfile_B'
            }
        }
        
        stage('Package and Archive Artifacts') {
            steps {
                // Tar and archive the generated HTML documentation
                sh 'tar -czvf doc.tar.gz html' 
                archiveArtifacts artifacts: 'doc.tar.gz', fingerprint: true
            }
        }
    }
}
