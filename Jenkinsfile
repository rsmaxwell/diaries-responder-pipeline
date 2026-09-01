pipeline {
  agent {
    kubernetes {
      yamlFile 'KubernetesPod.yaml'
    }
  }

  environment {
    FAMILY = 'linux'
    ARCHITECTURE = 'amd64'
  }


  stages {

    stage('prepare') {
      steps {
        container('tools') {
          dir('project') {
            echo "prepare the application (FAMILY=${env.FAMILY}, ARCH=${env.ARCHITECTURE})"
            checkout([
              $class: 'GitSCM',
              branches: [[name: '*/main']],
              userRemoteConfigs: [[url: 'https://github.com/rsmaxwell/diaries.git']],
              extensions: [
                [$class: 'SubmoduleOption',
                  disableSubmodules: false,
                  recursiveSubmodules: true,
                  parentCredentials: true,
                  reference: '',
                  trackingSubmodules: false
                ]
              ]
            ])
            sh('./scripts/prepare.sh')
          }
        }
      }
    }

    stage('deploy') {
      environment {
        GRADLE_USER_HOME = '/home/gradle/.gradle'
      }
      steps {
        container('gradle') {
          dir('project/diaries-responder') {
            echo 'build JAR and deploy to Archiva'
            sh('./scripts/deploy.sh')
          }
        }
      }
    }

    stage('image') {
      environment {
        IMAGE_REGISTRY  = 'docker.io'
        IMAGE_NAMESPACE = 'rsmaxwell'
        IMAGE_NAME      = 'diaries-responder'
      }
      steps {
        container('buildkitd') {
          dir('project/diaries-responder') {
            withCredentials([
              usernamePassword(
                credentialsId: 'docker-registry-creds',
                usernameVariable: 'DOCKER_USERNAME',
                passwordVariable: 'DOCKER_PASSWORD'
              )
            ]) {
              echo 'build docker image and publish to docker repository'

              sh('ls -l ./scripts')
              sh('git ls-files --stage scripts/image.sh || true')
              sh('file ./scripts/image.sh || true')
              sh('which sh || true')
              sh('which bash || true')
              sh('ls -l /bin/sh /bin/bash || true')

              sh('./scripts/image.sh')
            }
          }
        }
      }
    }
  }
}
