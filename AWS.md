export MY_CLUSTER=kingstonlee_cluster

export MY_INSTANCE_TYPE=t3a.large    #Customize your favorite machine type

export MY_REGION=us-east-1           #Customize your favorite region

export MY_ZONE=us-east-1c            #Customize your favorite zone

export MY_K8S_VERSION=1.29           #Customize your Kubernetes Version

export MY_BUCKET=kingstonlee_bucket  #Customize your bucket name

source ~/.bashrc                     #Set environment variables

`echo $MY_CLUSTER-$(date +%s)$RANDOM > eks_clustername`

eksctl create cluster \
  --name $(cat eks_clustername) \
  --version $MY_K8S_VERSION \
  --nodegroup-name klworkers1 \
  --nodes 1 \
  --nodes-min 1 \
  --nodes-max 3 \
  --node-type $MY_INSTANCE_TYPE \
  --ssh-public-key ~/.ssh/id_rsa.pub \
  --region $AWS_REGION \
  --ssh-access \
  --managed

