# Background
As kubernetes docs and Articles uses certificate to create or authenticate users for kubectl client. However there is one easy way to do it by using ServiceAccount. One can use ServiceAccount as a group to provide RBAC control authentication and it is very easy and descriptive. Here are the steps. All the steps will be executing in default namespace. We are going to create a pod readonly user which can get,list,watch any pod in all namespaces.

 - Create a ServiceAccount, say 'readonlyuser'.
```
kubectl create serviceaccount readonlyuser
```
 - Create cluster role, say 'readonlyuser'
```
kubectl create clusterrole readonlyuser --verb=get --verb=list --verb=watch --resource=pods
```
 - Create cluster role binding , say 'readonlyuser'.
```
kubectl create clusterrolebinding readonlyuser --serviceaccount=default:readonlyuser --clusterrole=readonlyuser
```
 - Now get the token from secret of ServiceAccount we have created before. we will use this token to authenticate user.
```
TOKEN=$(kubectl describe secrets "$(kubectl describe serviceaccount readonlyuser | grep -i Tokens | awk '{print $2}')" | grep token: | awk '{print $2}')
```
 - Now set the credentials for the user in kube config file. I am using 'read-only' as username.
```
kubectl config set-credentials vikash --token=$TOKEN
```
 - Now Create a Context say podreader, i am using my clustername 'kubernetes' here.
```
kubectl config set-context podreader --cluster=kubernetes --user=read-only
```
 -Finally use the context .
```
kubectl config use-context podreader
```
And that's it. Now one can execute ```kubectl get pods --all-namespaces```. one can also check the access by executing as given
```
~ : $ kubectl auth can-i get pods --all-namespaces
yes
~ : $ kubectl auth can-i create pods
no
~ : $ kubectl auth can-i delete pods
no
```

# Pre-requisite

 - Download the ENV certificate and token from below active accounts on server.
 - Below are currently available readOnly service account.

# Steps to configure read only user
 - Place the certificate file on server where kubetools are configured.
 - Run below commands to set up.

```
TOKEN=<ENV_TOKEN>
```

```
kubectl config set-cluster ${CLUSTER}_cluster --server=https://${CLUSTER_IP} --certificate-authority=<PATH_TO >/ca_data.pem --embed-certs=true
```

```
kubectl config set-credentials aqua-reader --token=$TOKEN
```

```
kubectl config set-context ${CLUSTER}_reader_context --cluster=${CLUSTER}_cluster --user=aqua-reader
```


# Verify configuration 
 - Use below commands to check if configuration is successful.

```
kubectl config use-context ${CLUSTER}_reader_context
```

```
kubectl get ns
```

# Known Issue
 - "Describe" is not permitted keyword for Cluster role hence keyword not permitted

# Support
Kindly reach out to Mark Fidler or Nipam Shah for any assistance required.