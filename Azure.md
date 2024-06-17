export MY_GROUP=klaks                        #Customize your resource group name  
export MY_CLUSTER=klaks1                     #Customize your cluster name  
export MY_VMSIZE=Standard_D2s_v5             #Customize your VM size  
export MY_LOCATION=eastus                    #Customize your location  
export MY_REGION="East US"                   #Customize region for Blob Storage  
export MY_CONTAINER=klcontainer              #Customize your container  
# export MY_OBJECT_STORAGE_PROFILE=myazblob1 #Customize your profile name  
export AZURE_STORAGE_ACCOUNT_ID=klazsa       #Customize your Storage Account  
export K8S_VERSION=1.29                      #Customize your Kubernetes Version  
export MY_PREFIX=$(echo $(whoami) | sed -e 's/\_//g' | sed -e 's/\.//g' | awk '{print tolower($0)}')  
export PATH=$PATH:~/aks  

