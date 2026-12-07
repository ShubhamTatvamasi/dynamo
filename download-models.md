# Download models

```bash
kubectl exec deployment/hf-model-downloader -it -- bash
```

```bash
SIZE=1.56 TB
MODEL=moonshotai/Kimi-K3.1-Pro

SIZE=510 GB
MODEL=deepseek-ai/DeepSeek-V4.1-Flash-1017
```

Check available storage before download:
```bash
kubectl exec deployment/hf-model-downloader -- df -h /models
```

download model:
```bash
kubectl exec deployment/hf-model-downloader -- sh -c '
set -e

MODEL="hf-internal-testing/tiny-random-gpt2"
DIR="${MODEL##*/}"
LOCAL_DIR="/models/$DIR"
S3_PATH="s3://${BUCKET_NAME}/models/$DIR/"

echo "Downloading $MODEL..."

hf download "$MODEL" --local-dir "$LOCAL_DIR"

echo "Uploading to Ceph Object Storage..."

aws s3 sync "$LOCAL_DIR" "$S3_PATH"

echo "Verifying upload..."

aws s3 ls "$S3_PATH"

echo "Cleaning up local files..."

rm -rf "$LOCAL_DIR"

echo "Completed successfully!"
'
```

List models:
```bash
kubectl exec deployment/hf-model-downloader -- sh -c '
aws s3 ls "s3://${BUCKET_NAME}/models/"
'
```

Delete a model from bucket:
```bash
kubectl exec deployment/hf-model-downloader -- sh -c '
aws s3 rm \
  "s3://${BUCKET_NAME}/models/tiny-random-gpt2/" \
  --recursive
'
```
