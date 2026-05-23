# Docker multi-branch pipeline 

- Create a multi-branch pipeline object in jenkins 
- Add the branch source as GitHub
- provide github repo url
- Add two following discover branches rules
  * Exclude all branches that are also filed in PR
  * Filter with wild character and put your branching strategy pattern for build trigger
- Create environment variables for target server ip, user and credential for the ssh key created earlier
- In the docker build stage add the following code to login to the target server with sshagent
```
stage('Build Docker Image and Run Container') {
            steps {
                echo "Login to the server"
                sshagent (["${SSH_CRED}"]) {
                    withEnv(["DOCKER_HOST=ssh://${DESTINATION_USER}@${DESTINATION_SERVER}"]) {
                        echo "Stop and remove existing container"
                        sh "docker stop app-test || true && docker rm app-test || true"
                        echo "Build new Docker image"
                        sh "docker build -t app-test:latest ."
                        echo "Run new Docker container"
                        sh "docker run -d --name app-test -p 3000:3000 app-test:latest"
                    }
                }
                
            }
        }
```

