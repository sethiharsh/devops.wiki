# Background
As kubernetes docs and Articles uses certificate to create or authenticate users for kubectl client. However there is one easy way to do it by using ServiceAccount. One can use ServiceAccount as a group to provide RBAC control authentication and it is very easy and descriptive. Here are the steps. All the steps will be executing in default namespace. We are going to create a pod readonly user which can get,list,watch any pod in all namespaces.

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