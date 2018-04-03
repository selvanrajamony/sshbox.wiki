# sshbox

## **Description:**
sshbox is a web-based ssh console to execute commands and manage multiple EC2 instances with different keypairs running across different Amazon Web Services (AWS) accounts.

This is built on top of KeyBox which is a web-based SSH console that centrally manages administrative access to systems. Web-based administration is combined with management and distribution of user's public SSH keys. Key management and administration is based on profiles assigned to defined users.

https://github.com/skavanagh/KeyBox

keyBox only uses one keypair to be binded in the application, hence it cannot be used for a scenario where there are EC2 instances having different keypairs in a single or across multiple AWS account.

This solution is for a scenario where you have EC2 instances in multiple AWS account and each account having its own keypair. EC2 instances inside a single account will have the same keypair. We have containerised the ssh KeyBox application, binding the keypair for each account in to a docker image. when user needs to access a EC2 instances from a account the image for that account will be launched and binded to a random port. The user can login to the keybox application and configure the EC2 instances details and connect it.