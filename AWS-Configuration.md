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

### Method 2: Environment Variables

Set these environment variables in your shell:

```bash
export AWS_ACCESS_KEY_ID=AKIA...YOURKEY
export AWS_SECRET_ACCESS_KEY=...YOURSECRET
export AWS_DEFAULT_REGION=us-east-1

# For temporary credentials (if using MFA or assumed roles)
export AWS_SESSION_TOKEN=...YOURTOKEN
```

### Method 3: AWS Profiles (For Multiple AWS Accounts)

If you work with multiple AWS accounts:

```bash
# Configure a named profile
aws configure --profile work
aws configure --profile personal

# Use a specific profile
export AWS_PROFILE=work

# Or specify per command
aws s3 ls --profile personal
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

### For Organization/Work AWS Accounts

If you're using a work AWS account, you may need:

#### Option A: IAM User Credentials
Ask your AWS administrator to:
1. Create an IAM user for you
2. Attach appropriate policies (see Required Permissions below)
3. Generate access keys for your user

#### Option B: AWS SSO (Single Sign-On)
If your organization uses AWS SSO:
1. Get SSO login URL from your administrator
2. Install AWS CLI v2
3. Configure SSO profile:
   ```bash
   aws configure sso
   ```

#### Option C: Assumed Role
For temporary credentials:
```bash
aws sts assume-role --role-arn arn:aws:iam::ACCOUNT:role/ROLE-NAME --role-session-name session-name
```

## Required AWS Permissions

Your AWS credentials need these permissions for the project:

### Minimum Required Policies

Attach these AWS managed policies to your IAM user:

```json
{
  "PolicyNames": [
    "AWSLambdaFullAccess",
    "AmazonAPIGatewayAdministrator", 
    "IAMFullAccess",
    "CloudFormationFullAccess",
    "AmazonS3FullAccess"
  ]
}
```

### Custom Policy (More Restrictive)

For better security, create a custom policy with only needed permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CDKBootstrapPermissions",
      "Effect": "Allow",
      "Action": [
        "cloudformation:*",
        "s3:*",
        "iam:*",
        "ssm:GetParameter",
        "ssm:PutParameter"
      ],
      "Resource": "*"
    },
    {
      "Sid": "LambdaPermissions",
      "Effect": "Allow",
      "Action": [
        "lambda:*",
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents",
        "logs:DescribeLogGroups",
        "logs:DescribeLogStreams"
      ],
      "Resource": "*"
    },
    {
      "Sid": "APIGatewayPermissions", 
      "Effect": "Allow",
      "Action": [
        "apigateway:*"
      ],
      "Resource": "*"
    }
  ]
}
```

## CDK-Specific Configuration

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

### Finding Your AWS Account ID

```bash
# Method 1: AWS CLI
aws sts get-caller-identity --query Account --output text

# Method 2: AWS Console
# Look at the top-right corner when logged in

# Method 3: From any AWS resource ARN
# arn:aws:service:region:123456789012:resource
```

### Choosing an AWS Region

Consider these factors when choosing a region:

**Popular Regions:**
- `us-east-1` (N. Virginia) - Cheapest, most services
- `us-west-2` (Oregon) - West coast, good performance  
- `eu-west-1` (Ireland) - Europe
- `ap-southeast-1` (Singapore) - Asia

**For this project**, `us-east-1` is recommended because:
- Lowest costs
- All required services available
- Best Lambda cold start performance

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

```bash
# Re-run bootstrap if it fails
npm run cdk:bootstrap

# Check what resources were created
aws cloudformation describe-stacks --stack-name CDKToolkit

# Clean up and retry (careful - this removes all CDK resources)
aws cloudformation delete-stack --stack-name CDKToolkit
```

## Cost Management

### Free Tier Usage

Monitor your AWS usage to stay within free tier:
1. Set up **billing alerts** in AWS Console
2. Use **AWS Cost Explorer** to track spending  
3. Enable **free tier usage alerts**

### Resource Cleanup

To avoid ongoing costs:

```bash
# Remove all project resources
npm run destroy

# This removes:
# - Lambda functions
# - API Gateway
# - CloudWatch logs (after retention period)
# - CloudFormation stack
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