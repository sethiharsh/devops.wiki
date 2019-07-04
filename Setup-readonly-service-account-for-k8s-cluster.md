# Pre-requisite

 - Download the ENV certificate and token from below active accounts on server.
 - Below are currently available readOnly service account.

| Cluster | Cluster IP | TOKEN | Certificate |
|---------|---------------|----------|-------------------|
| Appdev  | 10.216.115.56 |  [Appdev Token](files/appdev_token.txt "appdev.txt") | [Appdev Certificate](files/ca_data.pem "appdev_cert")|
| Appdev2  | 10.216.115.88 |  [Appdev Token](files/appdev_token.txt "appdev.txt") | [Appdev Certificate](files/ca_data.pem "appdev_cert")|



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