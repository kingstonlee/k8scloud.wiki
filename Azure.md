export MY_GROUP=klaks                        #Customize your resource group name  
export MY_CLUSTER=klaks1                     #Customize your cluster name  
export MY_VMSIZE=Standard_D2s_v5             #Customize your VM size  
export MY_LOCATION=eastus                    #Customize your location  
export MY_REGION="East US"                   #Customize region for Blob Storage  
export MY_CONTAINER=klcontainer              #Customize your container  
export AZURE_STORAGE_ACCOUNT_ID=klazsa       #Customize your Storage Account  
export K8S_VERSION=1.29                      #Customize your Kubernetes Version  
export MY_PREFIX=$(echo $(whoami) | sed -e 's/\_//g' | sed -e 's/\.//g' | awk '{print tolower($0)}')  
export PATH=$PATH:~/aks  

az group create --name $MY_PREFIX-$MY_GROUP --location $MY_LOCATION  
AKS_K8S_VERSION=$(az aks get-versions --location $MY_LOCATION --output table | awk '{print $1}' | grep $K8S_VERSION | head -1)  
az aks create \  
  --resource-group $MY_PREFIX-$MY_GROUP \  
  --name $MY_PREFIX-$MY_CLUSTER-$(date +%s) \  
  --location $MY_LOCATION \  
  --generate-ssh-keys \  
  --kubernetes-version $AKS_K8S_VERSION \  
  --node-count 1 \  
  --node-vm-size $MY_VMSIZE \  
  --enable-cluster-autoscaler \  
  --min-count 1 \  
  --max-count 3 \  
  --network-plugin azure  

az aks get-credentials -g $MY_PREFIX-$MY_GROUP -n $(az aks list -g $MY_PREFIX-$MY_GROUP -o table | grep $MY_PREFIX-$MY_CLUSTER | awk '{print $1}')  

echo '-------Deploy a PostgreSQL sample database'  

kubectl create namespace kl-postgresql  
helm repo add bitnami https://charts.bitnami.com/bitnami  
helm install --namespace kl-postgresql postgres bitnami/postgresql --set primary.persistence.size=1Gi  
kubectl -n kl-postgresql annotate pod/postgres-postgresql-0 backup.velero.io/backup-volumes=data  

