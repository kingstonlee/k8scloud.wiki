```export MY_CLUSTER=kingstonlee_cluster```

```export MY_INSTANCE_TYPE=t3a.large    #Customize your favorite machine type```

```export MY_REGION=us-east-1           #Customize your favorite region```

```export MY_ZONE=us-east-1c            #Customize your favorite zone```

```export MY_K8S_VERSION=1.29           #Customize your Kubernetes Version```

```export MY_BUCKET=kingstonlee_bucket  #Customize your bucket name```

```source ~/.bashrc                     #Set environment variables```

```echo $MY_CLUSTER-$(date +%s)$RANDOM > eks_clustername```

```eksctl create cluster \```
  ```--name $(cat eks_clustername) \```
  ```--version $MY_K8S_VERSION \```
  ```--nodegroup-name klworkers1 \```
  ```--nodes 1 \```
  ```--nodes-min 1 \```
  ```--nodes-max 3 \```
  ```--node-type $MY_INSTANCE_TYPE \```
  ```--ssh-public-key ~/.ssh/id_rsa.pub \```
  ```--region $AWS_REGION \```
  ```--ssh-access \```
  ```--managed```

```export my_eks_cluster=$(eksctl get clusters | grep -v NAME | grep workers1 | awk '{print }' | tail -1)```

```eksctl utils associate-iam-oidc-provider --cluster $my_eks_cluster --approve --region $AWS_REGION```

```eksctl create iamserviceaccount \```
  ```--name ebs-csi-controller-sa \```
  ```--namespace kube-system \```
  ```--cluster $my_eks_cluster \```
  ```--attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy \```
  ```--approve \```
  ```--role-only \```
  ```--role-name kl-AmazonEKS_EBS_CSI_DriverRole```

myaccount_id=$(aws sts get-caller-identity --query "Account" | sed -e 's/\"//g')
eksctl create addon --name aws-ebs-csi-driver --cluster $my_eks_cluster --service-account-role-arn arn:aws:iam::$myaccount_id:role/Yong-AmazonEKS_EBS_CSI_DriverRole --force

kubectl create -f https://raw.githubusercontent.com/kubernetes-csi/external-snapshotter/master/client/config/crd/snapshot.storage.k8s.io_volumesnapshotclasses.yaml
kubectl create -f https://raw.githubusercontent.com/kubernetes-csi/external-snapshotter/master/client/config/crd/snapshot.storage.k8s.io_volumesnapshotcontents.yaml
kubectl create -f https://raw.githubusercontent.com/kubernetes-csi/external-snapshotter/master/client/config/crd/snapshot.storage.k8s.io_volumesnapshots.yaml
kubectl create -f https://raw.githubusercontent.com/kubernetes-csi/external-snapshotter/master/deploy/kubernetes/snapshot-controller/rbac-snapshot-controller.yaml
kubectl create -f https://raw.githubusercontent.com/kubernetes-csi/external-snapshotter/master/deploy/kubernetes/snapshot-controller/setup-snapshot-controller.yaml
kubectl create -f https://raw.githubusercontent.com/kubernetes-sigs/aws-ebs-csi-driver/master/examples/kubernetes/dynamic-provisioning/manifests/storageclass.yaml

kubectl annotate sc gp2 storageclass.kubernetes.io/is-default-class-
kubectl annotate sc ebs-sc storageclass.kubernetes.io/is-default-class=true

kubectl create namespace yong-postgresql
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install --namespace yong-postgresql postgres bitnami/postgresql --set primary.persistence.size=1Gi