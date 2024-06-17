echo "-------Enabling Google Kubernetes Engine API"  
gcloud services enable container.googleapis.com  
  
#-------Set the environment variables"
export MY_CLUSTER=klgke              #Customize your favorite cluster name  
export MY_MACHINE_TYPE=e2-standard-2 #Customize your favorite machine type  
export MY_REGION=us-west1            #Customize your favorite region  
export MY_ZONE=us-west1-f            #Customize your favorite zone  
export K8S_VERSION=1.29              #Customize your GKE Version  
export MY_BUCKET=klbucket	     #Customize your bucket name  
export PATH=$PATH:~/gke  

gcloud container clusters create kingstonlee-$MY_CLUSTER-$(date +%s) \  
  --zone $MY_ZONE \  
  --num-nodes 1 \  
  --machine-type $MY_MACHINE_TYPE \  
  --release-channel=rapid \  
  --cluster-version 1.28.1-gke.1066000 \  
  --no-enable-basic-auth \  
  --addons=GcePersistentDiskCsiDriver \  
  --enable-autoscaling --min-nodes 1 --max-nodes 3  

echo '-------Deploy a PostgreSQL sample database'  

kubectl create namespace yong-postgresql  
helm repo add bitnami https://charts.bitnami.com/bitnami  
helm install --namespace yong-postgresql postgres bitnami/postgresql --set primary.persistence.size=1Gi  
kubectl -n yong-postgresql annotate pod/postgres-postgresql-0 backup.velero.io/backup-volumes=data  


