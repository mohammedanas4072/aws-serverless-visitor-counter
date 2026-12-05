# Serverless Visitor Counter on AWS

A static website that shows how many times it has been visited,
built entirely with serverless AWS services.

## Architecture
Browser → S3 (static website) → Lambda (Function URL) → DynamoDB
                                    ↓
                              CloudWatch Logs

## Services used
- **S3**: hosts the static website (HTML/JS)
- **Lambda (Python)**: counts visits through an atomic update
- **DynamoDB**: stores the visit count
- **IAM**: gives Lambda permission to use DynamoDB
- **CloudWatch**: logs and monitoring
- **AWS Budgets**: cost alarm

## How it works
1. The browser loads `index.html` from S3.
2. JavaScript calls the Lambda Function URL.
3. Lambda adds 1 to `visit_count` in DynamoDB and returns the new number.
4. The page displays the number.

> Note: replace `PASTE-YOUR-FUNCTION-URL-HERE` in `index.html` with your own Lambda Function URL.

## Problems I solved
- **S3 403 error:** fixed with a bucket policy and the Block Public Access settings
- **S3 404 error:** I had uploaded a folder instead of the file, so I re-uploaded `index.html` at the top level
- **IAM permission error:** attached the missing policy to the user and to the Lambda role

## What I would improve
- Restrict the IAM policy to only the `visitors` table (least privilege)
- Add CloudFront and HTTPS
- Add API Gateway with rate limiting
- Define everything as code (CloudFormation or Terraform)

## Screenshots
![Website](screenshots/website.png)
![DynamoDB](screenshots/dynamodb.png)
![Lambda Monitor](screenshots/lambda-monitor.png)
![CloudWatch Logs](screenshots/cloudwatch-logs.png)
