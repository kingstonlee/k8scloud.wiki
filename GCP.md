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


