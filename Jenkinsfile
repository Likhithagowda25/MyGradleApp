pipeline {
agent any

```
tools {
    jdk 'OpenJDK-17'
}

stages {
    stage('Checkout') {
        steps {
            git 'https://github.com/Likhithagowda25/MyGradleApp.git'
        }
    }

    stage('Build') {
        steps {
            sh 'chmod +x gradlew'
            sh './gradlew clean build'
        }
    }

    stage('Stage') {
        steps {
            sh './gradlew assemble'
        }
    }
}

post {
    success {
        archiveArtifacts artifacts: 'build/libs/*.jar', fingerprint: true
        junit 'build/test-results/test/*.xml'
    }
}
```

}

