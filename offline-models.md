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

Create PVC:
```
kubectl apply -f - << EOF
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: hf-model-downloader-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: ceph-block
  volumeMode: Filesystem
  resources:
    requests:
      storage: 2Ti
EOF
```

Deploy pod for downloading the models offline:
```yaml 
kubectl apply -f - <<'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hf-model-downloader
  labels:
    app: hf-model-downloader
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hf-model-downloader
  template:
    metadata:
      labels:
        app: hf-model-downloader
    spec:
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
              apk add --no-cache aws-cli bash tmux ca-certificates curl
              pip install --no-cache-dir --upgrade huggingface_hub
              mkdir -p /models
              echo "Hugging Face model downloader is ready"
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

            - name: AWS_ENDPOINT_URL
              value: "http://$(BUCKET_HOST):$(BUCKET_PORT)"

          volumeMounts:
            - name: model-storage
              mountPath: /models

      volumes:
        - name: model-storage
          persistentVolumeClaim:
            claimName: hf-model-downloader-pvc
EOF
```

Make bucket public:
```
kubectl exec deployment/hf-model-downloader -- sh -c '
cat > /tmp/public-read-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadOnly",
      "Effect": "Allow",
      "Principal": "*",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::$BUCKET_NAME",
        "arn:aws:s3:::$BUCKET_NAME/*"
      ]
    }
  ]
}
EOF

aws s3api put-bucket-policy \
  --bucket "$BUCKET_NAME" \
  --policy file:///tmp/public-read-policy.json
'
```
