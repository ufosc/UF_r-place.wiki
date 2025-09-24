# AWS Configuration Guide

This guide provides detailed instructions for setting up AWS credentials, understanding the required permissions, and configuring your environment for the UF r/place project.

## AWS Account Setup

### 1. Create an AWS Account

If you don't have an AWS account:
1. Visit [aws.amazon.com](https://aws.amazon.com/)
2. Click "Create an AWS Account"
3. Follow the registration process
4. **Important**: You'll need a credit card, but most usage will fall under the free tier

### 2. Understand AWS Free Tier

The project is designed to use AWS Free Tier resources:
- **Lambda**: 1M free requests per month, 400,000 GB-seconds compute
- **API Gateway**: 1M API calls per month for REST APIs
- **CloudWatch**: 10 custom metrics, 5GB log ingestion

## AWS Credentials Setup

You need AWS credentials to deploy infrastructure. There are several ways to set these up:

### Method 1: AWS CLI (Recommended for Beginners)

1. **Install AWS CLI**:
   ```bash
   # macOS (using Homebrew)
   brew install awscli
   
   # Linux/Windows - Download from AWS
   # https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
   ```

2. **Configure AWS CLI**:
   ```bash
   aws configure
   ```
   
   You'll be prompted for:
   - **AWS Access Key ID**: Your access key
   - **AWS Secret Access Key**: Your secret key  
   - **Default region name**: e.g., `us-east-1`
   - **Default output format**: `json` (recommended)

3. **Verify setup**:
   ```bash
   aws sts get-caller-identity
   ```

## Getting AWS Access Keys

### For Personal AWS Accounts

1. **Sign in to AWS Console** at [console.aws.amazon.com](https://console.aws.amazon.com/)

2. **Navigate to IAM**:
   - Click on your name in the top-right corner
   - Select "Security credentials"
   - OR go to Services → IAM → Users → [Your Username]

3. **Create Access Key**:
   - Scroll to "Access keys" section
   - Click "Create access key"
   - Choose "Command Line Interface (CLI)" as use case
   - Click "Next" → "Create access key"
   - **Important**: Copy both the Access Key ID and Secret Access Key immediately
   - Download the CSV file as backup

## Required AWS Permissions

Your AWS credentials need these permissions for the project:

### Minimum Required Policies for CDK Bootstrap and Deployment

Attach these AWS managed policies to your IAM user:

```json
{
  "PolicyNames": [
    "AWSLambdaFullAccess",
    "AmazonAPIGatewayAdministrator", 
    "IAMFullAccess",
    "AWSCloudFormationFullAccess",
    "AmazonS3FullAccess",
    "AmazonEC2ContainerRegistryFullAccess",
    "AmazonSSMFullAccess",
    "CloudWatchFullAccess"
  ]
}
```

### Environment Variables

The CDK deployment uses these environment variables:

```bash
# Required: Your AWS account ID (12 digits)
export CDK_ACCOUNT=123456789012

# Required: AWS region where you want to deploy
export CDK_REGION=us-east-1

# Optional: If using AWS profiles
export AWS_PROFILE=myprofile
```

## Environment File Setup

### Frontend Environment Variables

Create `web/.env.local` with your API URL:

```bash
# Replace with your actual API Gateway URL
NEXT_PUBLIC_API_URL=https://abc123def4.execute-api.us-east-1.amazonaws.com/prod/
```

**Important Notes:**
- The URL must end with a trailing slash `/`
- This file is git-ignored (never commit it)
- Use `NEXT_PUBLIC_` prefix for client-side variables

### Infrastructure Environment Variables

Create `infra/.env` (optional) for infrastructure-specific variables:

```bash
# CDK deployment configuration
CDK_ACCOUNT=123456789012
CDK_REGION=us-east-1

# Optional: Custom stack name
STACK_NAME=MyCustomStack
```

## AWS Regions and Availability

### Current Deployment

The project currently deploys to a single region specified by `CDK_REGION`.

### Multi-Region Deployment (Future)

To deploy to multiple regions in the future:

1. **Update CDK app** to create stacks per region:
   ```typescript
   const regions = ['us-east-1', 'eu-west-1'];
   regions.forEach(region => {
     new BackendStack(app, `UfRPlace-${region}`, {
       env: { account, region }
     });
   });
   ```

2. **Configure Route 53** for DNS routing
3. **Set up CloudFront** for global distribution

## Security Best Practices

### Access Key Security

- **Never commit** AWS credentials to version control
- **Rotate keys regularly** (every 90 days recommended)
- **Use least privilege** - only grant necessary permissions
- **Enable MFA** for your AWS account
- **Use temporary credentials** when possible

### Environment Variables

```bash
# Good: Use environment variables
export AWS_ACCESS_KEY_ID=...

# Bad: Never hardcode in scripts
AWS_ACCESS_KEY_ID=AKIA1234567890EXAMPLE
```

### CDK Bootstrap Security

The CDK bootstrap creates resources in your AWS account:
- **S3 bucket** for storing templates and assets
- **IAM roles** for CloudFormation execution
- **SSM parameters** for configuration

These are secure by default and required for CDK operation.

## Troubleshooting

### "Unable to resolve AWS account to use"

```bash
# Check if credentials are configured
aws sts get-caller-identity

# If this fails, reconfigure:
aws configure

# Or set environment variables:
export CDK_ACCOUNT=123456789012
export CDK_REGION=us-east-1
```

### "Access Denied" Errors

1. **Check permissions** - Your IAM user needs the required policies
2. **Verify region** - Make sure you're deploying to the intended region
3. **Check account ID** - Ensure CDK_ACCOUNT matches your actual account

### "Region not supported"

Some AWS services aren't available in all regions. Stick to major regions like:
- `us-east-1`, `us-west-2`
- `eu-west-1`, `eu-central-1`  
- `ap-southeast-1`, `ap-northeast-1`

### Bootstrap Issues

**"User is not authorized to perform: ecr:CreateRepository"**

This error occurs when your IAM user lacks permissions to create ECR repositories during CDK bootstrap:

```bash
# Solution 1: Add the missing ECR permissions
aws iam attach-user-policy --user-name your-username --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryFullAccess

# Solution 2: Add SSM permissions if you also see SSM errors
aws iam attach-user-policy --user-name your-username --policy-arn arn:aws:iam::aws:policy/AmazonSSMFullAccess

# Then retry bootstrap
npm run cdk:bootstrap
```

**CDK Bootstrap Failed - General Recovery**

```bash
# Re-run bootstrap if it fails
npm run cdk:bootstrap

# Check what resources were created
aws cloudformation describe-stacks --stack-name CDKToolkit

# If bootstrap partially failed, clean up and retry
aws cloudformation delete-stack --stack-name CDKToolkit
# Wait for deletion to complete, then retry
npm run cdk:bootstrap
```

**Environment Variables Missing**

```bash
# Make sure these are set before bootstrap
export CDK_ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
export CDK_REGION=$(aws configure get region)

# Verify they're set correctly
echo "Account: $CDK_ACCOUNT"
echo "Region: $CDK_REGION"

# Then bootstrap
npm run cdk:bootstrap
```

**Cleanup/Destroy Issues**

```bash
# If destroy hangs or fails, check the CloudFormation console
aws cloudformation describe-stack-events --stack-name UfRPlaceBackend

# Force delete stuck resources (careful!)
aws cloudformation delete-stack --stack-name UfRPlaceBackend

# If CDK bootstrap cleanup fails
aws cloudformation describe-stack-events --stack-name CDKToolkit

# Clean up individual resources if stack delete fails
aws s3 rb s3://cdktoolkit-stagingbucket-* --force  # Replace with actual bucket name
aws cloudformation delete-stack --stack-name CDKToolkit
```

## Cost Management

### Free Tier Usage

Monitor your AWS usage to stay within free tier:
1. Set up **billing alerts** in AWS Console
2. Use **AWS Cost Explorer** to track spending  
3. Enable **free tier usage alerts**

### Resource Cleanup

To avoid ongoing costs, you can clean up resources at different levels:

#### Option 1: Destroy Project Resources Only (Recommended)

```bash
# Remove all project resources (keeps CDK bootstrap resources)
npm run destroy

# This removes:
# - Lambda functions
# - API Gateway  
# - IAM roles created by the project
# - CloudWatch log groups (after retention period)
# - CloudFormation stack (UfRPlaceBackend)
```

#### Option 2: Complete Cleanup (Everything)

```bash
# 1. First destroy the project resources
npm run destroy

# 2. Then remove CDK bootstrap resources (optional - only if you won't use CDK again)
aws cloudformation delete-stack --stack-name CDKToolkit

# 3. Verify all stacks are deleted
aws cloudformation list-stacks --stack-status-filter DELETE_COMPLETE --query 'StackSummaries[?contains(StackName, `CDK`) || contains(StackName, `UfRPlace`)].{Name:StackName,Status:StackStatus}' --output table
```

#### What Gets Deleted

**Project Resources (`npm run destroy`):**
- Lambda function and execution role
- API Gateway REST API
- CloudWatch log groups (after retention)
- CloudFormation stack
- **Cost**: $0 (everything is within free tier)

**CDK Bootstrap Resources (`CDKToolkit` stack):**
- S3 bucket for CDK assets 
- IAM roles for CloudFormation
- SSM parameters for configuration
- ECR repository for container assets
- **Cost**: ~$0.02/month for S3 storage

#### Verification Commands

```bash
# Check remaining stacks
aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE

# Check for remaining Lambda functions
aws lambda list-functions --query 'Functions[?starts_with(FunctionName, `UfRPlace`)].FunctionName'

# Check for remaining API Gateways
aws apigateway get-rest-apis --query 'items[?name==`UfRPlaceApi`].{Name:name,Id:id}'
```

## Multiple Environment Setup

### Development vs Production

Set up separate AWS accounts or use prefixes:

```bash
# Development
export CDK_ACCOUNT=111111111111
export CDK_REGION=us-east-1
npm run cdk:deploy

# Production  
export CDK_ACCOUNT=222222222222
export CDK_REGION=us-east-1
npm run cdk:deploy
```

### Environment-Specific Stacks

Modify `infra/bin/app.ts` to support multiple environments:

```typescript
const env = process.env.NODE_ENV || 'dev';
const stack = new BackendStack(app, `UfRPlace-${env}`, {
  env: { account, region }
});
```

Then deploy with:
```bash
NODE_ENV=production npm run cdk:deploy
```