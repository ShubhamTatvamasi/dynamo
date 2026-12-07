# s3 policy

apply bucket policy:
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

Remove policy:
```
kubectl exec deployment/hf-model-downloader -- \
  aws s3api delete-bucket-policy \
  --bucket "$BUCKET_NAME"
```

verify:
```
kubectl exec deployment/hf-model-downloader -- \
  aws s3api get-bucket-policy \
  --bucket "$BUCKET_NAME"
```
