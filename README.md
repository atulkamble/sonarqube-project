# sonarqube-basic-project

## Jenkins SonarQube setup

The Jenkins pipeline runs `pysonar` on the Jenkins agent. Make sure `pysonar`
is installed and available on the agent's `PATH`.

1. In **Manage Jenkins → Credentials**, add a **Secret text** credential
   containing a SonarQube user token, with ID `sonar-token`.
2. Ensure the Jenkins Credentials Binding plugin is installed so the pipeline
   can expose that credential to `pysonar` as `SONAR_TOKEN`.
3. Save the Jenkins configuration and run the pipeline again.

The SonarQube host URL and project key are set in [Jenkinsfile](./Jenkinsfile).
Keep the token in Jenkins credentials, not in the repository.