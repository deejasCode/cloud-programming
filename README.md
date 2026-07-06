# Cloud  Programming - AWS Webpage Deployment
The project implements a highly available and globally accessible webpage on Amazon Web Services (AWS) utilizing Terraform for Infrastructure as Code.

## Prerequisites
- Terraform v1.15+
- AWS CLI v2+
- An AWS account with an IAM user with Administrator Access

## Setup
1. Clone this repository
2. Set up your AWS credentials by executing the aws configure command and providing your Access Key ID, Secret Access Key, and the region (eu-central-1).

## Deployment
```
terraform init
terraform plan
terraform apply
```

## Testing
Once deployed, the terminal will print two URLs:
- `alb_url` - the Application Load Balancer URL
- `cloudfront_url` - the CloudFront CDN URL

## Teardown
To remove all resources and avoid being charged:  
`terraform destroy`  
Type `yes` when prompted.