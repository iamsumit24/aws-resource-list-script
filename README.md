# AWS Resource List Script

A Bash script to list AWS resources across multiple services in a given AWS region.

## Features
- Supports 14+ AWS services (EC2, RDS, S3, CloudFront, VPC, IAM, Route53, CloudWatch, CloudFormation, Lambda, SNS, SQS, DynamoDB, EBS)
- Table output for EC2 instances
- Text/JSON output for other services
- Error handling for AWS CLI installation & configuration

## Usage
```bash
./aws_resource_list.sh <aws_region> <aws_service>


Example:
./aws_resource_list.sh us-east-1 ec2


Requirements
AWS CLI installed and configured

