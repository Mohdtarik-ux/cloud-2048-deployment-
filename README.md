# Coud-2048-Deployment-
"Deploying a 2048 game on AWS EKS - a cloud learning project."

# Steps to Reproduce

 Update System on Ubuntu

Run: sudo apt update && sudo apt upgrade -y


 ##Install AWS CLI

Download: curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
Unzip: unzip awscliv2.zip
Install: sudo ./aws/install
Verify: aws --version

##Install eksctl

Download: curl -sL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz" | tar xz -C /tmp
Move: sudo mv /tmp/eksctl /usr/local/bin/
Verify: eksctl version
<img width="1366" height="768" alt="Screenshot from 2025-08-28 04-19-12" src="https://github.com/user-attachments/assets/9dd6dce3-769a-4453-b5ef-55f28fa7ce39" />

