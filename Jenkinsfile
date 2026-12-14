pipeline {
    agent { label 'linux' }
    tools {
        // react-scripts 4 does not build on current Node.js, so this stays on Node 18.
        // package.json pins a newer postcss under postcss-safe-parser so Node 17+ can load it.
        nodejs '18'
    }

    environment {
        // webpack 4 (inside react-scripts 4) hashes with MD4, which Node 17+ only allows
        // with the legacy OpenSSL provider. Drop this once react-scripts is upgraded.
        NODE_OPTIONS = '--openssl-legacy-provider'
    }

    options {
        // Stop a hung npm install from holding an executor
        timeout(time: 15, unit: 'MINUTES')
        // Same retention as the Unity Jenkinsfiles
        buildDiscarder(logRotator(numToKeepStr: '25', artifactNumToKeepStr: '1'))
    }

    stages {
        stage("Checkout"){
            steps {
                checkout scm
            }
        }
        stage("Install dependencies"){
            steps {
                sh 'npm ci'
            }
        }
        stage("Build"){
            steps {
                // CI=true would make Create React App fail the build on lint warnings.
                // CI=false stays only until those warnings are fixed.
                sh 'CI=false npm run build'
            }
        }
        stage("Archive"){
            steps {
                // Fingerprinting allows us to find where a build came from (ie archive files -> version)
                // allowEmptyArchive: false fails the build if no files match
                archiveArtifacts artifacts: 'build/**/*',
                                 fingerprint: true,
                                 allowEmptyArchive: false
            }
        }
    }
}
