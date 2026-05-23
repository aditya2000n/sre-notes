# Steps to setup jenkins from scratch

- Create a docker VM
- Get the jenkins docker image
- run the following containers - dind, jenkins
- After jenkins run on the host 8080 it asks for admin password which is stored in the given path in the ui in the container
- create a new user with admin privileges

<!-- Adding a new destination server to deploy -->
# How to add a new jenkins deployment target

- Install jenkins sshagent plugin
- Create a ssh private key credentials with unique id in jenkins of the user in the target vm which has privilege to run docker commands


