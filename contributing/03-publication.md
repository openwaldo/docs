# Configure publication

Use the writable S3 lookaside supplied by the index maintainers:

```
waldo config set lookaside s3://BUCKET/PREFIX
waldo config set lookaside.region us-east-2
waldo lookaside login
waldo lookaside status
```

A `file://` lookaside is only for local testing. Do not commit local object
URLs to the public index.
