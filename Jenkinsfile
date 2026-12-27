// Give every multibranch job its own persistent Gradle home. Builds of the same
// branch are serialised by disableConcurrentBuilds(). Shared by 'test' and 'deploy'.
def GRADLE_HOME_SETUP = '''#!/bin/sh
              set -eu
              if [ "${BRANCH_NAME:-main}" != main ]; then
                branch_key=$(printf '%s' "$BRANCH_NAME" | sha256sum | cut -d ' ' -f 1)
                branch_home="${GRADLE_USER_HOME}/branches/${branch_key}"
                install -d -m 0700 "${GRADLE_USER_HOME}/branches" "$branch_home"
                install -m 0600 "${GRADLE_USER_HOME}/gradle.properties" "$branch_home/gradle.properties"
                export GRADLE_USER_HOME="$branch_home"
              fi
              printf 'Effective GRADLE_USER_HOME=%s\\n' "$GRADLE_USER_HOME"
'''

pipeline {
  agent {
    kubernetes {
      yamlFile 'KubernetesPod.yaml'
    }
  }

  options {
    disableConcurrentBuilds()
    timestamps()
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

    // 0104-CHG: run the Responder tests; a failure stops the build before anything is published.
    stage('test') {
      environment {
        GRADLE_USER_HOME = '/home/gradle/.gradle-responder'
        // 0108-CHG: Testcontainers uses the pod's private Docker-in-Docker daemon.
        DOCKER_HOST = 'tcp://127.0.0.1:2375'
        TESTCONTAINERS_HOST_OVERRIDE = '127.0.0.1'
      }
      steps {
        container('docker') {
          echo 'verify the disposable Docker service used by Testcontainers'
          sh('docker info')
        }
        container('gradle') {
          dir('project') {
            echo 'run the Responder tests'
            sh(GRADLE_HOME_SETUP + '''
              ./gradlew :diaries-responder:test
            ''')
          }
        }
      }
      post {
        always {
          junit(testResults: 'project/diaries-responder/build/test-results/test/*.xml', allowEmptyResults: false)
        }
      }
    }

    stage('deploy') {
      environment {
        GRADLE_USER_HOME = '/home/gradle/.gradle-responder'
      }
      steps {
        container('gradle') {
          dir('project/diaries-responder') {
            echo 'build JAR and deploy to Archiva'
            sh(GRADLE_HOME_SETUP + '''
              ./scripts/deploy.sh
            ''')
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
