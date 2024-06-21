# Install awscli on MacOS  

curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"  
sudo installer -pkg AWSCLIV2.pkg -target /  

# Confirm  

which aws  
aws --version  

# Install kubectl on MacOS  

curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.30.0/2024-05-12/bin/darwin/amd64/kubectl  

# Download sha checksum to confirm
curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.30.0/2024-05-12/bin/darwin/amd64/kubectl.sha256  
openssl sha1 -sha256 kubectl  

# Setup PATH

mkdir -p $HOME/bin && cp ./kubectl $HOME/bin/kubectl && export PATH=$HOME/bin:$PATH  
echo 'export PATH=$HOME/bin:$PATH' >> ~/.bash_profile  

# Confirm  
kubectl version --client  

# First setup 
aws eks update-kubeconfig --region <region> --name <name>



