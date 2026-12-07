# Offline Models

Create bucket:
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

Get bucket name:
```bash
kubectl get objectbucketclaim models -o jsonpath='{.spec.bucketName}'
```

Get keys:
```
kubectl get secret models -o json \
  | jq -r '.data | to_entries[] | "\(.key)=\(.value | @base64d)"'
```


