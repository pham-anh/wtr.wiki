# Terms
* Master
* Nodes
* Pods
* Services

# Commands on Cloud Shell

## Kubernetes cluster list

```
anhpham89@inspired-micron-198514:~$ gcloud container clusters list
NAME         LOCATION           MASTER_VERSION  MASTER_IP       MACHINE_TYPE  NODE_VERSION  NUM_NODES  STATUS
cluster-pqa  asia-northeast1-c  1.8.8-gke.0     xxx.xxx.xxx.xx  g1-small      1.8.8-gke.0   1          RUNNING
```

## Enable `kubectrl` command

```
anhpham89@inspired-micron-198514:~$ gcloud container clusters get-credentials cluster-pqa --zone asia-northeast1-c --project inspired-micron-198514
Fetching cluster endpoint and auth data.
kubeconfig entry generated for cluster-pqa.
```

## List pods
```
anhpham89@inspired-micron-198514:~$ kubectl get nodes
NAME                                         STATUS    ROLES     AGE       VERSION
gke-cluster-pqa-default-pool-a6a4d6cd-7dpp   Ready     <none>    32m       v1.8.8-gke.0
```

## Enable kubernetes dashboard
```
anhpham89@inspired-micron-198514:~$ kubectl proxy
Starting to serve on 127.0.0.1:8001
```

