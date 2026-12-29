Setup Guide for ArgoCD on EKS
To set up ArgoCD on Amazon EKS, follow the steps below:

Install eksctl
Install kubectl
Install and configure AWS CLI
Create IAM Role for EKS
Configure AWS CLI
🔹 Install eksctl on Windows
Open PowerShell as Administrator.
Download the latest eksctl binary:
Invoke-WebRequest -Uri "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_windows_amd64.zip" -OutFile "eksctl.zip"
Extract the ZIP file:
Expand-Archive -Path "eksctl.zip" -DestinationPath "C:\eksctl" -Force
Add eksctl to PATH:
[System.Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\eksctl", [System.EnvironmentVariableTarget]::Machine)
Open a new terminal and verify:
eksctl version
🔹 Install kubectl on Windows
Download the latest stable kubectl binary:
curl -LO "https://dl.k8s.io/release/v1.32.0/bin/windows/amd64/kubectl.exe"
Move the binary to a directory in your system PATH:
move .\kubectl.exe C:\Windows\System32\
Verify installation:
kubectl version --client
🔹 Install AWS CLI on Windows
Follow the official AWS documentation: 👉 Install AWS CLI on Windows [https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html]
For Linux Environments
Install eksctl on Linux

# Download latest release
curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz"

# Extract
tar -xzf eksctl_$(uname -s)_amd64.tar.gz

# Move to /usr/local/bin
sudo mv eksctl /usr/local/bin/

# Verify
eksctl version
Install kubectl on Linux

# Download the latest stable kubectl binary
curl -LO "https://dl.k8s.io/release/$(curl -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

# Make it executable and move to PATH
chmod +x kubectl
sudo mv kubectl /usr/local/bin/

# Verify installation
kubectl version --client
Install AWS CLI on Linux

# Download the installer
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

# Unzip and run the installer
unzip awscliv2.zip
sudo ./aws/install

# Verify
aws --version
Configure AWS CLI

aws configure
AWS Access Key ID
AWS Secret Access Key
Default region name (e.g., us-east-1)
Default output format (e.g., json)
Create IAM Role or user for AWS
