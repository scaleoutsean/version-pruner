# version-pruner

```sh
./version-pruner --help
Usage of ./version-pruner:
  -access-key-id string
        AWS access key ID
  -bucket string
        Bucket name (required)
  -endpoint string
        S3 endpoint URL (for S3-compatible storage)
  -execute
        Execute deletes. Without this flag, dry-run only
  -force-path-style
        Use path-style S3 addressing (default true)
  -from-utc string
        Only evaluate versions at or after this RFC3339 UTC timestamp
  -include-current-hour-deletes
        Allow delete candidates from the current UTC hour
  -insecure-tls
        Disable TLS verification
  -keep-first
        Keep oldest version in each time bucket
  -keep-last
        Keep newest version in each time bucket (default true)
  -lock-error-policy string
        Object Lock retention lookup error policy: protect|fail (default "protect")
  -max-delete-per-run int
        Safety cap on deletes per run (default 1000)
  -plan-out string
        Write delete plan to JSON file
  -profile string
        AWS profile name
  -region string
        S3 region (default "us-east-1")
  -ret-daily int
        Keep one version per day for N days after hourly window (default 7)
  -ret-hourly int
        Keep one version per hour for N recent hours (default 24)
  -ret-weekly int
        Keep one version per week for N weeks after daily window (default 3)
  -s3key string
        Object key to prune (required)
  -secret-access-key string
        AWS secret access key
  -test-mode
        Load versions from --versions-json instead of querying S3
  -to-utc string
        Only evaluate versions at or before this RFC3339 UTC timestamp
  -versions-json string
        Path to JSON fixture for --test-mode
  -yes
        Skip interactive confirmation prompt during --execute
```
        
