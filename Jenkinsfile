pipeline  {
  agent { label 'node2' }
  stages {
    stage('Run Script') {
      steps {
        sh 'chmod +x ./deploy.sh'
        sh './deploy.sh'
      }
    }
  }
}
