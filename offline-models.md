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
kubectl get configmap models -o yaml
```

Get keys:
```
kubectl get secret models -o json \
  | jq -r '.data | to_entries[] | "\(.key)=\(.value | @base64d)"'
```

Deploy pod for downloading the models offline:
```yaml 
kubectl apply -f - << EOF
apiVersion: v1
kind: Pod
metadata:
  name: hf-model-downloader
  labels:
    app: hf-model-downloader
spec:
  restartPolicy: Never
  containers:
    - name: downloader
      image: python:3.15-alpine
      imagePullPolicy: Always
      command:
        - /bin/sh
        - -c
      args:
        - |
          set -e

          apk add --no-cache aws-cli bash ca-certificates

          pip install --no-cache-dir --upgrade huggingface_hub

          mkdir -p /models

          echo "Hugging Face downloader is ready"
          sleep infinity

      env:
        - name: AWS_ACCESS_KEY_ID
          valueFrom:
            secretKeyRef:
              name: models
              key: AWS_ACCESS_KEY_ID

        - name: AWS_SECRET_ACCESS_KEY
          valueFrom:
            secretKeyRef:
              name: models
              key: AWS_SECRET_ACCESS_KEY

        - name: AWS_DEFAULT_REGION
          value: us-east-1

        - name: BUCKET_NAME
          valueFrom:
            configMapKeyRef:
              name: models
              key: BUCKET_NAME

        - name: BUCKET_HOST
          valueFrom:
            configMapKeyRef:
              name: models
              key: BUCKET_HOST

        - name: BUCKET_PORT
          valueFrom:
            configMapKeyRef:
              name: models
              key: BUCKET_PORT

        - name: AWS_ENDPOINT
          value: "http://$(BUCKET_HOST):$(BUCKET_PORT)"
EOF
```
