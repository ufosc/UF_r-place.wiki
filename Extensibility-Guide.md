# Extensibility Guide

This guide explains how to extend the UF r/place project with new AWS resources, API endpoints, and frontend features. The project is designed with modularity in mind to make additions straightforward.

## Architecture Principles

The project follows these principles to ensure extensibility:

- **Modular Constructs**: Infrastructure components are separated into reusable CDK constructs
- **Workspace Separation**: Clear boundaries between frontend and backend
- **Type Safety**: Full TypeScript support for safe refactoring
- **Environment Isolation**: Easy configuration for multiple deployment environments

## Adding New AWS Resources

### 1. Adding a Database (DynamoDB)

Let's add DynamoDB to store canvas pixel data:

#### Step 1: Create a Database Construct

Create `infra/lib/constructs/database-construct.ts`:

```typescript
import { RemovalPolicy } from 'aws-cdk-lib';
import { Construct } from 'constructs';
import { Table, AttributeType, BillingMode } from 'aws-cdk-lib/aws-dynamodb';

export class DatabaseConstruct extends Construct {
  public readonly pixelTable: Table;

  constructor(scope: Construct, id: string) {
    super(scope, id);

    this.pixelTable = new Table(this, 'PixelTable', {
      tableName: 'uf-rplace-pixels',
      partitionKey: { name: 'id', type: AttributeType.STRING },
      billingMode: BillingMode.PAY_PER_REQUEST,
      removalPolicy: RemovalPolicy.DESTROY, // For development
    });
  }
}
```

#### Step 2: Add to Main Stack

Update `infra/lib/backend-stack.ts`:

```typescript
import { Stack, StackProps, CfnOutput } from 'aws-cdk-lib';
import { Construct } from 'constructs';
import { ApiConstruct } from './constructs/api-construct';
import { DatabaseConstruct } from './constructs/database-construct';

export class BackendStack extends Stack {
  constructor(scope: Construct, id: string, props?: StackProps) {
    super(scope, id, props);

    // Add database
    const database = new DatabaseConstruct(this, 'Database');

    // Update API construct to use database
    const api = new ApiConstruct(this, 'Api', {
      pixelTable: database.pixelTable
    });

    // Outputs
    new CfnOutput(this, 'ApiUrl', {
      value: api.apiUrl,
      description: 'Base URL for the API Gateway',
    });

    new CfnOutput(this, 'PixelTableName', {
      value: database.pixelTable.tableName,
      description: 'Name of the DynamoDB table for pixels',
    });
  }
}
```

#### Step 3: Update API Construct

Modify `infra/lib/constructs/api-construct.ts`:

```typescript
import { Duration } from 'aws-cdk-lib';
import { Construct } from 'constructs';
import { LambdaRestApi, EndpointType } from 'aws-cdk-lib/aws-apigateway';
import { NodejsFunction } from 'aws-cdk-lib/aws-lambda-nodejs';
import { Runtime } from 'aws-cdk-lib/aws-lambda';
import { Table } from 'aws-cdk-lib/aws-dynamodb';
import { join } from 'node:path';

interface ApiConstructProps {
  pixelTable: Table;
}

export class ApiConstruct extends Construct {
  public readonly apiUrl: string;

  constructor(scope: Construct, id: string, props: ApiConstructProps) {
    super(scope, id);

    const commonLambdaProps = {
      runtime: Runtime.NODEJS_20_X,
      timeout: Duration.seconds(5),
      bundling: {
        minify: true,
        sourceMap: true,
        target: 'node20',
        sourcesContent: false,
      },
      environment: {
        PIXEL_TABLE_NAME: props.pixelTable.tableName,
        POWERTOOLS_LOG_LEVEL: 'INFO',
      },
    };

    // Hello endpoint (existing)
    const helloFn = new NodejsFunction(this, 'HelloHandler', {
      ...commonLambdaProps,
      entry: join(process.cwd(), 'lambda/hello.ts'),
      handler: 'handler',
    });

    // New pixel endpoints
    const getPixelsFn = new NodejsFunction(this, 'GetPixelsHandler', {
      ...commonLambdaProps,
      entry: join(process.cwd(), 'lambda/get-pixels.ts'),
      handler: 'handler',
    });

    const setPixelFn = new NodejsFunction(this, 'SetPixelHandler', {
      ...commonLambdaProps,
      entry: join(process.cwd(), 'lambda/set-pixel.ts'),
      handler: 'handler',
    });

    // Grant permissions
    props.pixelTable.grantReadData(getPixelsFn);
    props.pixelTable.grantWriteData(setPixelFn);

    // API Gateway
    const api = new LambdaRestApi(this, 'RestApi', {
      handler: helloFn,
      proxy: false,
      deployOptions: {
        stageName: 'prod',
      },
      endpointConfiguration: {
        types: [EndpointType.REGIONAL],
      },
      defaultCorsPreflightOptions: {
        allowOrigins: ['*'],
        allowMethods: ['GET', 'POST', 'OPTIONS'],
      },
    });

    // Routes
    api.root.addResource('hello').addMethod('GET');
    
    const pixelsResource = api.root.addResource('pixels');
    pixelsResource.addMethod('GET', new LambdaIntegration(getPixelsFn));
    pixelsResource.addMethod('POST', new LambdaIntegration(setPixelFn));

    this.apiUrl = api.url;
  }
}
```

### 2. Adding a Load Balancer (ALB)

For high traffic scenarios, add an Application Load Balancer:

#### Step 1: Create Load Balancer Construct

Create `infra/lib/constructs/load-balancer-construct.ts`:

```typescript
import { Duration } from 'aws-cdk-lib';
import { Construct } from 'constructs';
import { 
  ApplicationLoadBalancer, 
  ApplicationTargetGroup,
  TargetType,
  Protocol,
  ListenerAction
} from 'aws-cdk-lib/aws-elasticloadbalancingv2';
import { 
  Vpc, 
  SubnetType, 
  SecurityGroup, 
  Port 
} from 'aws-cdk-lib/aws-ec2';

export class LoadBalancerConstruct extends Construct {
  public readonly alb: ApplicationLoadBalancer;
  public readonly vpc: Vpc;

  constructor(scope: Construct, id: string) {
    super(scope, id);

    // Create VPC
    this.vpc = new Vpc(this, 'Vpc', {
      maxAzs: 2,
      natGateways: 0, // Use only public subnets for cost savings
      subnetConfiguration: [
        {
          name: 'Public',
          subnetType: SubnetType.PUBLIC,
        }
      ]
    });

    // Security Group
    const albSecurityGroup = new SecurityGroup(this, 'AlbSecurityGroup', {
      vpc: this.vpc,
      description: 'Security group for ALB',
      allowAllOutbound: true,
    });

    albSecurityGroup.addIngressRule(
      Peer.anyIpv4(),
      Port.tcp(80),
      'Allow HTTP traffic'
    );

    // Application Load Balancer
    this.alb = new ApplicationLoadBalancer(this, 'Alb', {
      vpc: this.vpc,
      internetFacing: true,
      securityGroup: albSecurityGroup,
    });

    // Default listener
    this.alb.addListener('HttpListener', {
      port: 80,
      protocol: Protocol.HTTP,
      defaultAction: ListenerAction.fixedResponse(200, {
        contentType: 'text/plain',
        messageBody: 'UF r/place Load Balancer is running',
      }),
    });
  }
}
```

### 3. Adding WebSocket Support

For real-time pixel updates:

#### Step 1: Create WebSocket Construct

Create `infra/lib/constructs/websocket-construct.ts`:

```typescript
import { Duration } from 'aws-cdk-lib';
import { Construct } from 'constructs';
import { WebSocketApi, WebSocketStage } from 'aws-cdk-lib/aws-apigatewayv2';
import { WebSocketLambdaIntegration } from 'aws-cdk-lib/aws-apigatewayv2-integrations';
import { NodejsFunction } from 'aws-cdk-lib/aws-lambda-nodejs';
import { Runtime } from 'aws-cdk-lib/aws-lambda';
import { Table } from 'aws-cdk-lib/aws-dynamodb';
import { join } from 'node:path';

interface WebSocketConstructProps {
  connectionsTable: Table;
}

export class WebSocketConstruct extends Construct {
  public readonly webSocketUrl: string;

  constructor(scope: Construct, id: string, props: WebSocketConstructProps) {
    super(scope, id);

    const commonLambdaProps = {
      runtime: Runtime.NODEJS_20_X,
      timeout: Duration.seconds(30),
      environment: {
        CONNECTIONS_TABLE_NAME: props.connectionsTable.tableName,
      },
    };

    // Lambda functions
    const connectFn = new NodejsFunction(this, 'ConnectHandler', {
      ...commonLambdaProps,
      entry: join(process.cwd(), 'lambda/websocket-connect.ts'),
      handler: 'handler',
    });

    const disconnectFn = new NodejsFunction(this, 'DisconnectHandler', {
      ...commonLambdaProps,
      entry: join(process.cwd(), 'lambda/websocket-disconnect.ts'),
      handler: 'handler',
    });

    const messageFn = new NodejsFunction(this, 'MessageHandler', {
      ...commonLambdaProps,
      entry: join(process.cwd(), 'lambda/websocket-message.ts'),
      handler: 'handler',
    });

    // Grant permissions
    props.connectionsTable.grantReadWriteData(connectFn);
    props.connectionsTable.grantReadWriteData(disconnectFn);
    props.connectionsTable.grantReadWriteData(messageFn);

    // WebSocket API
    const webSocketApi = new WebSocketApi(this, 'WebSocketApi', {
      connectRouteOptions: { integration: new WebSocketLambdaIntegration('ConnectIntegration', connectFn) },
      disconnectRouteOptions: { integration: new WebSocketLambdaIntegration('DisconnectIntegration', disconnectFn) },
      defaultRouteOptions: { integration: new WebSocketLambdaIntegration('MessageIntegration', messageFn) },
    });

    const stage = new WebSocketStage(this, 'WebSocketStage', {
      webSocketApi,
      stageName: 'prod',
      autoDeploy: true,
    });

    this.webSocketUrl = stage.url;
  }
}
```

## Adding New API Endpoints

### Step-by-Step Process

1. **Create Lambda Function**
2. **Add to API Construct**  
3. **Update Frontend**
4. **Deploy and Test**

### Example: Adding a Canvas Size Endpoint

#### Step 1: Create Lambda Function

Create `infra/lambda/get-canvas-size.ts`:

```typescript
import { APIGatewayProxyHandlerV2 } from 'aws-lambda';

export const handler: APIGatewayProxyHandlerV2 = async () => {
  return {
    statusCode: 200,
    headers: {
      'content-type': 'application/json',
    },
    body: JSON.stringify({ 
      width: 1000, 
      height: 1000,
      lastUpdate: new Date().toISOString()
    }),
  };
};
```

#### Step 2: Add to API Construct

Update `infra/lib/constructs/api-construct.ts`:

```typescript
// Add new Lambda function
const getCanvasSizeFn = new NodejsFunction(this, 'GetCanvasSizeHandler', {
  ...commonLambdaProps,
  entry: join(process.cwd(), 'lambda/get-canvas-size.ts'),
  handler: 'handler',
});

// Add new route
const canvasResource = api.root.addResource('canvas');
canvasResource.addResource('size').addMethod('GET', new LambdaIntegration(getCanvasSizeFn));
```

#### Step 3: Update Frontend

Add to `web/app/page.tsx`:

```typescript
export default async function Page() {
  const apiUrl = process.env.NEXT_PUBLIC_API_URL;
  let message = 'Loading...';
  let canvasSize = null;
  
  try {
    if (!apiUrl) throw new Error('NEXT_PUBLIC_API_URL not set');
    
    // Existing hello call
    const helloRes = await fetch(`${apiUrl}hello`, { cache: 'no-store' });
    const helloData = await helloRes.json();
    message = helloData.message;

    // New canvas size call
    const sizeRes = await fetch(`${apiUrl}canvas/size`, { cache: 'no-store' });
    canvasSize = await sizeRes.json();
  } catch (e: any) {
    message = `Error: ${e.message}`;
  }

  return (
    <main style={{ fontFamily: 'sans-serif', padding: 24 }}>
      <h1>UF r/place</h1>
      <p>API says: {message}</p>
      {canvasSize && (
        <p>Canvas size: {canvasSize.width} x {canvasSize.height}</p>
      )}
    </main>
  );
}
```

## Extending the Frontend

### Adding New Pages

#### Step 1: Create New Page

Create `web/app/canvas/page.tsx`:

```typescript
'use client';

import { useEffect, useState } from 'react';

interface PixelData {
  x: number;
  y: number;
  color: string;
}

export default function CanvasPage() {
  const [pixels, setPixels] = useState<PixelData[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const fetchPixels = async () => {
      try {
        const apiUrl = process.env.NEXT_PUBLIC_API_URL;
        const response = await fetch(`${apiUrl}pixels`);
        const data = await response.json();
        setPixels(data);
      } catch (error) {
        console.error('Failed to fetch pixels:', error);
      } finally {
        setLoading(false);
      }
    };

    fetchPixels();
  }, []);

  if (loading) return <div>Loading canvas...</div>;

  return (
    <div>
      <h1>r/place Canvas</h1>
      <div style={{ 
        display: 'grid', 
        gridTemplateColumns: 'repeat(100, 5px)',
        gap: '1px' 
      }}>
        {/* Render pixels here */}
      </div>
    </div>
  );
}
```

#### Step 2: Add Navigation

Update `web/app/layout.tsx`:

```typescript
import './globals.css';
import type { Metadata } from 'next';
import Link from 'next/link';

export const metadata: Metadata = {
  title: 'UF r/place',
  description: 'Simple r/place clone frontend',
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body>
        <nav style={{ padding: '1rem', background: '#f0f0f0' }}>
          <Link href="/">Home</Link> | 
          <Link href="/canvas">Canvas</Link>
        </nav>
        {children}
      </body>
    </html>
  );
}
```

### Adding Components

#### Step 1: Create Components Directory

Create `web/app/components/PixelCanvas.tsx`:

```typescript
'use client';

import { useState, useEffect } from 'react';

interface PixelCanvasProps {
  width: number;
  height: number;
  apiUrl: string;
}

export default function PixelCanvas({ width, height, apiUrl }: PixelCanvasProps) {
  const [selectedColor, setSelectedColor] = useState('#000000');

  const handlePixelClick = async (x: number, y: number) => {
    try {
      await fetch(`${apiUrl}pixels`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({ x, y, color: selectedColor }),
      });
    } catch (error) {
      console.error('Failed to set pixel:', error);
    }
  };

  return (
    <div>
      <div>
        <label>Color: </label>
        <input 
          type="color" 
          value={selectedColor} 
          onChange={(e) => setSelectedColor(e.target.value)} 
        />
      </div>
      
      <canvas 
        width={width} 
        height={height}
        onClick={(e) => {
          const rect = e.currentTarget.getBoundingClientRect();
          const x = Math.floor(e.clientX - rect.left);
          const y = Math.floor(e.clientY - rect.top);
          handlePixelClick(x, y);
        }}
        style={{ border: '1px solid #ccc', cursor: 'crosshair' }}
      />
    </div>
  );
}
```

## Environment Configuration

### Multiple Environments

#### Step 1: Update CDK App

Modify `infra/bin/app.ts`:

```typescript
#!/usr/bin/env node
import 'source-map-support/register';
import 'dotenv/config';
import * as cdk from 'aws-cdk-lib';
import { BackendStack } from '../lib/backend-stack';

const app = new cdk.App();

const environment = process.env.NODE_ENV || 'dev';
const stackName = `UfRPlace-${environment}`;

const stack = new BackendStack(app, stackName, {
  env: {
    account: process.env.CDK_ACCOUNT ?? process.env.CDK_DEFAULT_ACCOUNT,
    region: process.env.CDK_REGION ?? process.env.CDK_DEFAULT_REGION ?? 'us-east-1',
  },
});

cdk.Tags.of(stack).add('Project', 'UF_r-place');
cdk.Tags.of(stack).add('Environment', environment);
```

#### Step 2: Environment-Specific Deployment

```bash
# Deploy to development
NODE_ENV=dev npm run cdk:deploy

# Deploy to production
NODE_ENV=prod npm run cdk:deploy
```

## Monitoring and Observability

### Adding CloudWatch Dashboards

Create `infra/lib/constructs/monitoring-construct.ts`:

```typescript
import { Construct } from 'constructs';
import { Dashboard, GraphWidget, Metric } from 'aws-cdk-lib/aws-cloudwatch';
import { Function as LambdaFunction } from 'aws-cdk-lib/aws-lambda';

interface MonitoringConstructProps {
  lambdaFunctions: LambdaFunction[];
}

export class MonitoringConstruct extends Construct {
  constructor(scope: Construct, id: string, props: MonitoringConstructProps) {
    super(scope, id);

    const dashboard = new Dashboard(this, 'Dashboard', {
      dashboardName: 'UF-rPlace-Monitoring',
    });

    // Lambda metrics
    props.lambdaFunctions.forEach((fn, index) => {
      dashboard.addWidgets(
        new GraphWidget({
          title: `${fn.functionName} - Invocations`,
          left: [fn.metricInvocations()],
        }),
        new GraphWidget({
          title: `${fn.functionName} - Duration`,
          left: [fn.metricDuration()],
        }),
        new GraphWidget({
          title: `${fn.functionName} - Errors`,
          left: [fn.metricErrors()],
        })
      );
    });
  }
}
```

## Testing Strategy

### Unit Tests for Lambda Functions

Create `infra/lambda/__tests__/hello.test.ts`:

```typescript
import { handler } from '../hello';

describe('Hello Handler', () => {
  it('should return hello message', async () => {
    const result = await handler({} as any, {} as any, {} as any);
    
    expect(result.statusCode).toBe(200);
    expect(JSON.parse(result.body)).toEqual({
      message: 'Hello from UF r/place API!'
    });
  });
});
```

### Integration Tests

Create `tests/integration/api.test.ts`:

```typescript
import { APIClient } from '../utils/api-client';

describe('API Integration Tests', () => {
  const apiClient = new APIClient(process.env.TEST_API_URL!);

  it('should get hello message', async () => {
    const response = await apiClient.get('/hello');
    expect(response.message).toBe('Hello from UF r/place API!');
  });

  it('should set and get pixels', async () => {
    await apiClient.post('/pixels', { x: 10, y: 10, color: '#FF0000' });
    const pixels = await apiClient.get('/pixels');
    expect(pixels).toContainEqual({ x: 10, y: 10, color: '#FF0000' });
  });
});
```

## Deployment Strategies

### CI/CD Pipeline

#### GitHub Actions

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to AWS

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        
    - name: Install dependencies
      run: npm install
      
    - name: Build
      run: npm run build
      
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v2
      with:
        aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
        aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        aws-region: us-east-1
        
    - name: Deploy to AWS
      run: npm run cdk:deploy
      env:
        CDK_ACCOUNT: ${{ secrets.CDK_ACCOUNT }}
        CDK_REGION: us-east-1
```

## Performance Optimization

### Lambda Performance

1. **Cold Start Optimization**:
   ```typescript
   // Use provisioned concurrency for critical functions
   const criticalFn = new NodejsFunction(this, 'CriticalHandler', {
     // ... other props
     reservedConcurrentExecutions: 10,
   });

   new Alias(this, 'CriticalAlias', {
     aliasName: 'LIVE',
     version: criticalFn.currentVersion,
     provisionedConcurrencyConfig: {
       provisionedConcurrentExecutions: 5,
     },
   });
   ```

2. **Bundle Optimization**:
   ```typescript
   bundling: {
     minify: true,
     sourceMap: false, // Disable in production
     target: 'node20',
     externalModules: ['aws-sdk'], // Exclude AWS SDK v2
   }
   ```

### Frontend Performance

1. **Static Generation**:
   ```typescript
   // For pages that don't need real-time data
   export const revalidate = 3600; // Revalidate every hour
   ```

2. **Image Optimization**:
   ```typescript
   import Image from 'next/image';

   <Image 
     src="/canvas-preview.png" 
     alt="Canvas Preview"
     width={500}
     height={500}
     priority
   />
   ```

## Resource Management During Development

### Testing New Features

When adding new AWS resources, follow this development cycle:

```bash
# 1. Deploy changes
npm run cdk:deploy

# 2. Test your new functionality
npm run dev

# 3. If you need to remove resources during development
npm run destroy

# 4. Re-deploy clean version
npm run cdk:deploy
```

### Managing Costs During Development

- **Clean up frequently**: Use `npm run destroy` when not actively developing
- **Monitor usage**: Check AWS Console for resource usage
- **Iterative development**: Deploy → test → destroy → repeat
- **Free Tier resources**: Stick to Lambda, API Gateway, DynamoDB for development

### Cleanup Commands Reference

```bash
# Remove project resources only (keeps CDK bootstrap)
npm run destroy

# Complete cleanup (everything)
npm run destroy
aws cloudformation delete-stack --stack-name CDKToolkit

# Verify cleanup
aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE
```

For detailed cleanup instructions, see the [AWS Configuration Guide](AWS-Configuration.md).

---

This extensibility guide provides a foundation for growing your r/place clone into a full-featured application. Each addition follows the established patterns and maintains the project's focus on simplicity and modularity.