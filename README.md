# diaries-responder-pipeline

This repository contains the Jenkins pipeline used to build the production Docker image for `rsmaxwell/diaries-responder`.

## Inputs

- Source repository: `rsmaxwell/diaries-responder`
- Pipeline files:
  - `Jenkinsfile`
  - `kubernetes.pod`

## Output

- Docker image: `<registry>/<image-name>:<tag>`

## Build stages

...

## Gradle cache isolation (0063-DEF)

The `deploy` stage uses `/home/gradle/.gradle-responder` on the existing
`gradle-pvc`. The builder provisioning script installs the managed
`gradle.properties` here with mode `0600` and UID/GID `1000:1000`. Other
multibranch jobs get distinct persistent branch-key subdirectories, and
`disableConcurrentBuilds()` prevents same-branch contention. The Reader
uses an independent home; the original `.gradle` cache is untouched.
