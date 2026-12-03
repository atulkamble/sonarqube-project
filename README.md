# sonarqube-basic-project

## Jenkins SonarQube setup

The Jenkins pipeline requires the Jenkins SonarQube Scanner and SonarQube
Scanner plugins.

1. In **Manage Jenkins → Tools → SonarQube Scanner installations**, add a
   scanner installation named `mySonar` (or update the `tool` name in
   [Jenkinsfile](./Jenkinsfile) to match).
2. In **Manage Jenkins → System → SonarQube installations**, add a server
   installation named `mySonar` (or update the `withSonarQubeEnv` name in
   [Jenkinsfile](./Jenkinsfile) to match). Set its server URL and select a
   Jenkins **Secret text** credential containing a SonarQube user token.
3. Save the Jenkins configuration and run the pipeline again.

These are separate Jenkins settings: configuring the scanner tool alone does
not create the SonarQube server installation. Names must match the respective
`tool` and `withSonarQubeEnv` arguments exactly. Keep server URLs and tokens in
Jenkins configuration/credentials, not in the repository.