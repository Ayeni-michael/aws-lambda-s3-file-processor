# Serverless File Processor with AWS Lambda and S3

An event-driven pipeline on AWS: when a CSV file is uploaded to an S3 bucket, a Lambda function runs automatically, parses the file, and writes a summary back to the same bucket. No servers to provision or manage.

## Architecture

```
Upload CSV  ->  S3 bucket (uploads/)  ->  s3:ObjectCreated event  ->  Lambda (Python)
                                                                          |
                                      S3 bucket (processed/)  <-----------+
                                      <filename>.summary.txt
```

## What it does

1. A file lands in `uploads/`.
2. S3 fires an `ObjectCreated` event with the `uploads/` prefix filter.
3. Lambda reads the file, counts the data rows, and lists the column names.
4. Lambda writes `processed/<filename>.summary.txt`.

Example output for `sample-data/test.csv`:

```
File: test.csv
Rows: 3
Columns: name, age, city
```

## Repository layout

```
.
├── src/lambda_function.py            # Lambda handler (Python)
├── iam/lambda-s3-access-policy.json  # Least-privilege inline policy for the execution role
├── sample-data/test.csv              # Sample file for testing
└── README.md
```

## Setup

1. **Create an S3 bucket** (keep Block Public Access on) and add two folders: `uploads/` and `processed/`.
2. **Create an IAM role** for Lambda:
   - Attach the AWS managed policy `AWSLambdaBasicExecutionRole` (CloudWatch Logs).
   - Add an inline policy from `iam/lambda-s3-access-policy.json`, replacing `YOUR-BUCKET-NAME` with your bucket name.
3. **Create the Lambda function** (Python runtime) and choose the role from step 2.
4. **Paste in `src/lambda_function.py`** and click **Deploy**.
5. **Add an S3 trigger:**
   - Bucket: your bucket
   - Event type: All object create events
   - Prefix: `uploads/`
6. **Test:** upload `sample-data/test.csv` to `uploads/` and check `processed/` for the summary file. Logs are in CloudWatch under `/aws/lambda/<function-name>`.

## Key concepts

- **Event-driven architecture:** the function runs only when S3 sends an event, so there is no idle compute.
- **Execution role vs. trigger permission:** the role controls what the function can access (read `uploads/`, write `processed/`), while the S3 trigger's resource-based policy controls who can invoke the function.
- **Least privilege:** `GetObject` is limited to `uploads/*` and `PutObject` to `processed/*`.
- **Recursive invocation:** reading and writing the same bucket can cause an infinite loop. The `uploads/` prefix filter on the trigger, plus a key check in the code, stops the function from reacting to its own output. Separate input and output buckets are the safer production setup.
- **Cold vs. warm starts:** the first invocation after idle time shows an `Init Duration` in the CloudWatch `REPORT` line, and later invocations do not.
- **Pricing:** pay per request and per GB-second of compute.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `AccessDenied` in the logs | Role policy missing or wrong bucket name in the ARN |
| Nothing happens on upload | File was uploaded outside `uploads/`, or the trigger prefix is missing the trailing slash |
| Decode error in the logs | A non-text file was uploaded (this version expects UTF-8 CSV) |
| Code changes not taking effect | Forgot to click **Deploy** |

## Possible improvements

- Add image resizing with Pillow through a Lambda layer.
- Use separate input and output buckets.
- Add error handling and a dead-letter queue for failed events.
- Define the infrastructure as code (AWS SAM or Terraform).

## Screenshots

Add your screenshots to a `docs/` folder and link them here: the trigger diagram, the IAM policy, the `uploads/` and `processed/` folders, and the CloudWatch logs.
