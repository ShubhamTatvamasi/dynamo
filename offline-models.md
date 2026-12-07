# Offline Models


```yaml
kubectl apply -f - << EOF
apiVersion: objectbucket.io/v1alpha1
kind: ObjectBucketClaim
metadata:
  name: models
spec:
  generateBucketName: models
  storageClassName: ceph-bucket
EOF
```


```bash
kubectl get objectbucketclaim models -o jsonpath='{.spec.bucketName}'
```
