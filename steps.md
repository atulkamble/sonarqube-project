```
// jenkins server 

git clone https://github.com/atulkamble/ec2-jenkins
terraform init 
terraform plan 
terraform apply 

ssh >>
server-ip:9000

// sonarqube manual installation 

https://github.com/atulkamble/ec2-sonarqube

// sonarqube project 

1. login to sonarqube server 
2. Install `pysonar` on the Jenkins agent and make sure it is available on
   the agent's `PATH`.

3. create project sonarqube-basic-project 
4. Create a SonarQube token and store it as a Jenkins Secret text credential.
   Do not commit the token to the repository.

5. >> create local project on sonarqube server

git clone https://github.com/atulkamble/sonarqube-basic-project
cd sonarqube-basic-project
git checkout test 

6. To scan manually, run:

pysonar \
  --sonar-host-url=http://54.196.206.14:9000 \
  --sonar-token="$SONAR_TOKEN" \
  --sonar-project-key=basic-python-project

Set `SONAR_TOKEN` through a secure environment or secret manager; do not put
the token directly in the command or repository.

7. // run pipeline with github

// fork and clone project, maintain project code from your side
https://github.com/atulkamble/sonarqube-basic-project

8. // Pipeline Run and add following settings

Manage Jenkins → Credentials → Add Credentials

Kind:        Secret text
Secret:      SonarQube token (enter securely; do not commit)
ID:          sonar-token


```

Install the Jenkins Credentials Binding plugin and ensure `pysonar` is
available on the Jenkins agent. The pipeline reads the token from the
`sonar-token` Jenkins credential; do not commit or print it.

