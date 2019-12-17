### clouddrive mount
clouddrive mount -s [subscription] -g [resource group name] -n [storage name] -f [in name]

### clouddrive delete
clouddrive unmount

### yaml pod create
kubectl apply -f [file.yaml]

### pod delelte
kubectl delete deployment [podname] -n [namespace]

### pod　検索
kubectl get pod -n [namespace]

### pod log
kubectl logs -f [pod name] -n [pod namespace]

### pod  access
kubectl exec -it [pod name] bash -n [pod namespace]
