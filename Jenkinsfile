pipeline  {
  agent { label 'node1' }
  stages {
    stage('Run Script') {
      steps {
        sh 'chmod +x ./deploy.sh
        sh './deploy.sh
      }
    }
  }
}
