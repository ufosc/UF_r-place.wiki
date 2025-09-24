# Welcome to the UF r/place Wiki!

This wiki contains comprehensive documentation for the UF r/place project - a modern, extensible r/place clone built with AWS serverless architecture.

## 📚 Documentation

### Getting Started
- **[Getting Started](Getting-Started.md)** - Complete setup guide for new developers
- **[AWS Configuration](AWS-Configuration.md)** - Detailed AWS setup and credential management

### Project Information  
- **[Project Overview](Project-Overview.md)** - Architecture, technologies, and design principles
- **[Extensibility Guide](Extensibility-Guide.md)** - How to add new features and AWS resources

## 🚀 Quick Links

### For New Contributors
1. Start with [Getting Started](Getting-Started.md) to set up your development environment
2. Read [AWS Configuration](AWS-Configuration.md) to configure your AWS credentials
3. Review [Project Overview](Project-Overview.md) to understand the architecture

### For Experienced Developers
1. Check out [Extensibility Guide](Extensibility-Guide.md) to add new features
2. Browse the existing code structure described in [Project Overview](Project-Overview.md)

## 🏗️ Project Structure

```
UF_r-place/
├── infra/          # AWS CDK Infrastructure  
│   ├── lib/        # CDK constructs and stacks
│   └── lambda/     # Lambda function handlers
└── web/            # Next.js Frontend Application
    └── app/        # App Router pages and components
```

## ⚡ Quick Start Commands

```bash
# Clone and setup
git clone https://github.com/ufosc/UF_r-place.git
cd UF_r-place
npm install

# Deploy backend
npm run cdk:bootstrap  # First time only
npm run cdk:deploy

# Run frontend
npm run dev

# Cleanup (when done)
npm run destroy       # Remove all AWS resources
```

## 🛠️ Technologies Used

- **Frontend**: Next.js 14, React 18, TypeScript
- **Backend**: AWS Lambda, API Gateway, CDK
- **Infrastructure**: AWS CDK, CloudFormation
- **Development**: npm workspaces, ESLint, esbuild

## 📖 Additional Resources

- [Main Project Repository](https://github.com/ufosc/UF_r-place)
- [AWS CDK Documentation](https://docs.aws.amazon.com/cdk/)
- [Next.js Documentation](https://nextjs.org/docs)

## 🤝 Contributing

This project is designed for educational purposes and contributions from the UF Open Source Club community. The architecture prioritizes:

- **Simplicity** - Easy to understand and modify
- **Extensibility** - Straightforward to add new features  
- **Cost Efficiency** - Designed to run within AWS Free Tier
- **Best Practices** - Following AWS and React patterns

---

*For questions or issues, please refer to the documentation pages above or check the project's GitHub repository.*
