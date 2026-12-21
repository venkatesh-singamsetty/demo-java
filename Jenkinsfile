pipeline {
  agent { label 'java' }
  options { timestamps(); timeout(time: 15, unit: 'MINUTES') }
  stages {
    stage('Test & Build') {
      steps { container('java') { sh 'java -version && chmod +x gradlew && ./gradlew test build --no-daemon' } }
    }
  }
}
