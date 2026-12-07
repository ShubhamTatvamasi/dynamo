

```yaml
kubectl apply -f - <<'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: hf-model-download-upload
spec:
  backoffLimit: 3
  template:
    metadata:
      labels:
        app: hf-model-download-upload
    spec:
      restartPolicy: OnFailure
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

              apk add --no-cache aws-cli ca-certificates curl
              pip install --no-cache-dir --upgrade huggingface_hub

              # MODEL="deepseek-ai/DeepSeek-V4.1-Flash-1017"
              MODEL=moonshotai/Kimi-K3.1-Pro
              DIR="${MODEL##*/}"
              LOCAL_DIR="/models/$DIR"
              S3_PATH="s3://${BUCKET_NAME}/models/$DIR/"

              echo "Downloading $MODEL..."
              hf download "$MODEL" --local-dir "$LOCAL_DIR"

              echo "Uploading to Ceph Object Storage..."
              aws s3 sync "$LOCAL_DIR" "$S3_PATH" \
                --exclude ".cache/*"

              echo "Verifying upload..."
              aws s3 ls "$S3_PATH" --recursive

              echo "Cleaning up local files..."
              rm -rf "$LOCAL_DIR"

              echo "Completed successfully!"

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

```bash
kubectl delete job hf-model-download-upload
kubectl delete deploy hf-model-downloader
kubectl delete pvc hf-model-downloader-pvc
```
