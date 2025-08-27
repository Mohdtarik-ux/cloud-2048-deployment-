# Coud-2048-Deployment-
"Deploying a 2048 game on AWS EKS - a cloud learning project."
Live URL : k8s-game2048-ingress2-184c5765e8-128220114.us-east-1.elb.amazonaws.com 

# Steps to Reproduce

 Update System on Ubuntu

Run: sudo apt update && sudo apt upgrade -y


 ##Install AWS CLI

Download: curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
Unzip: unzip awscliv2.zip
Install: sudo ./aws/install
Verify: aws --version

##Install eksctl

Install eksctl

Download: curl -sL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz" | tar xz -C /tmp
Move: sudo mv /tmp/eksctl /usr/local/bin/
Verify: eksctl version

<img width="1366" height="768" alt="eksctl" src="https://github.com/user-attachments/assets/c8f12082-68f1-437a-9361-ea3ea1b934ec" />

Install kubectl

Download: curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
Make executable: chmod +x ./kubectl
Move: sudo mv ./kubectl /usr/local/bin/
Verify: kubectl version --client

Create an EKS Cluster

Run: eksctl create cluster --name my-cluster --region eu-north-1
If "AlreadyExistsException" error, delete: eksctl delete cluster --region eu-north-1 --name my-cluster
Verify: eksctl get cluster

<img width="1366" height="768" alt="create cluster" src="https://github.com/user-attachments/assets/710592c7-3c08-441a-8047-d3b46f5f007d" />

apiVersion: apps/v1
kind: Deployment
metadata:
  name: game-2048
spec:
  selector:
    matchLabels:
      app: game-2048
  replicas: 1
  template:
    metadata:
      labels:
        app: game-2048
    spec:
      containers:
      - image: alexwhen/docker-2048
        name: game-2048
        ports:
        - containerPort: 80

Create 2048-service.yaml with:

apiVersion: v1
kind: Service
metadata:
  name: game-2048
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 80
    protocol: TCP
  selector:
    app: game-2048

    #Cloud-2048-deploy-images
    <img width="1366" height="768" alt="Screenshot from 2025-08-28 04-09-30" src="https://github.com/user-attachments/assets/7dea6557-b755-4981-95c1-79a742406da8" />
<img width="1366" height="768" alt="Screenshot from 2025-08-28 04-09-11" src="https://github.com/user-attachments/assets/c0baa38f-34f9-417a-98e1-a51e53ac3a99" />
<img width="1366" height="768" alt="Screenshot from 2025-08-28 04-08-57" src="https://github.com/user-attachments/assets/185ed7ab-f63d-4719-a4a9-d610122567f0" />


    
##References

AWS EKS: https://docs.aws.amazon.com/eks/latest/userguide/
eksctl: https://eksctl.io/
2048 Sample App: https://docs.aws.amazon.com/eks/latest/userguide/auto-elb-example.html

#contact
mohdtarik@0423gmail.com



 




