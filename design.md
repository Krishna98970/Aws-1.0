# AWS Beginner Project Design

## High-Level System Architecture

### Architecture Overview

The system follows a three-tier architecture pattern optimized for learning AWS fundamentals while maintaining cost efficiency:

```
Internet → CloudFront → S3 (Static) + ALB → EC2 (API) → RDS (Database)
                     ↓
                 S3 (File Storage)
```

### Core Components

- **Frontend Tier**: Static web assets served via S3 and CloudFront
- **Application Tier**: REST API hosted on EC2 with Application Load Balancer
- **Data Tier**: RDS MySQL database for structured data, S3 for file storage
- **Security Layer**: IAM roles, Security Groups, and HTTPS throughout
- **Monitoring Layer**: CloudWatch for logs, metrics, and health checks

## AWS Services Used and Their Roles

### Compute Services

**Amazon EC2 (Elastic Compute Cloud)**
- Role: Host the REST API backend application
- Instance Type: t3.micro (Free Tier eligible)
- Purpose: Run Node.js/Express or Python/Flask application
- Benefits: Full control over application environment, cost-effective for learning

**AWS Lambda (Optional Enhancement)**
- Role: Serverless functions for specific tasks
- Purpose: File processing, scheduled tasks, or API endpoints
- Benefits: Pay-per-use, automatic scaling, no server management

### Storage Services

**Amazon S3 (Simple Storage Service)**
- Role: Static website hosting and file storage
- Buckets:
  - `project-static-website`: Frontend assets (HTML, CSS, JS)
  - `project-user-uploads`: User-uploaded files
- Purpose: Durable, scalable storage with web hosting capabilities
- Benefits: 99.999999999% durability, integrated with CloudFront

**Amazon RDS (Relational Database Service)**
- Role: Managed database for application data
- Engine: MySQL 8.0 (Free Tier: db.t3.micro)
- Purpose: Store user accounts, application data, file metadata
- Benefits: Automated backups, patches, high availability options

### Networking and Content Delivery

**Amazon CloudFront**
- Role: Content Delivery Network (CDN)
- Purpose: Cache and deliver static content globally
- Benefits: Improved performance, HTTPS termination, cost reduction

**Application Load Balancer (ALB)**
- Role: Distribute traffic to EC2 instances
- Purpose: Health checks, SSL termination, future scaling
- Benefits: High availability, automatic scaling support

**Amazon VPC (Virtual Private Cloud)**
- Role: Network isolation and security
- Components: Public/private subnets, Internet Gateway, NAT Gateway
- Purpose: Secure network architecture with controlled access

### Security and Identity

**AWS IAM (Identity and Access Management)**
- Role: Access control and permissions
- Components: Roles, policies, users
- Purpose: Secure access to AWS resources with least privilege

**AWS Certificate Manager (ACM)**
- Role: SSL/TLS certificate management
- Purpose: Enable HTTPS across all services
- Benefits: Free certificates, automatic renewal

### Monitoring and Management

**Amazon CloudWatch**
- Role: Monitoring, logging, and alerting
- Components: Logs, Metrics, Alarms, Dashboards
- Purpose: Application health monitoring and troubleshooting

## Application Workflow

### User Registration and Authentication Flow

1. User accesses website via CloudFront URL
2. Registration form submits to API via HTTPS
3. API validates input and hashes password
4. User data stored in RDS database
5. Success response returned to frontend
6. Login process validates credentials against RDS
7. JWT token issued for authenticated sessions

### File Upload Workflow

1. User selects file in web interface
2. Frontend requests pre-signed S3 URL from API
3. API generates secure upload URL with expiration
4. File uploaded directly to S3 bucket
5. S3 triggers notification to API (optional)
6. File metadata stored in RDS database
7. User receives confirmation of successful upload

### Data Operations (CRUD) Workflow

1. Frontend makes authenticated API request
2. API validates JWT token and permissions
3. Database query executed via RDS connection
4. Results processed and formatted
5. JSON response returned to frontend
6. UI updated with new data

## Data Flow Description

### Static Content Flow
```
User Request → CloudFront → S3 Static Bucket → CloudFront Cache → User
```

### API Request Flow
```
User → CloudFront → ALB → EC2 API → RDS Database
                        ↓
                   S3 File Storage
```

### File Upload Flow
```
User → Pre-signed URL Request → API → S3 Direct Upload
                              ↓
                         RDS Metadata Storage
```

### Data Models

**User Table**
- id (Primary Key)
- email (Unique)
- password_hash
- created_at
- updated_at

**Files Table**
- id (Primary Key)
- user_id (Foreign Key)
- filename
- s3_key
- file_size
- content_type
- created_at

## Security Design

### Network Security

**VPC Configuration**
- Public Subnet: ALB, NAT Gateway
- Private Subnet: EC2 instances, RDS database
- Security Groups: Restrictive inbound rules
- NACLs: Additional network-level protection

**Security Groups Rules**
- ALB: Allow HTTPS (443) from internet
- EC2: Allow HTTP (80) from ALB only
- RDS: Allow MySQL (3306) from EC2 only

### Application Security

**Authentication and Authorization**
- JWT tokens for session management
- Password hashing using bcrypt
- Input validation and sanitization
- SQL injection prevention via parameterized queries

**Data Protection**
- HTTPS everywhere (TLS 1.2+)
- S3 bucket encryption at rest
- RDS encryption at rest
- Secure environment variable management

**Access Control**
- IAM roles with minimal permissions
- S3 bucket policies restricting access
- Pre-signed URLs for secure file uploads
- API rate limiting and request validation

## Deployment Architecture

### Infrastructure as Code

**AWS CloudFormation Templates**
- VPC and networking components
- Security groups and IAM roles
- RDS database instance
- S3 buckets with proper policies
- CloudFront distribution

### Deployment Pipeline

**Manual Deployment (Phase 1)**
1. Deploy infrastructure via CloudFormation
2. Launch EC2 instance with application code
3. Configure database schema and initial data
4. Upload static assets to S3
5. Configure CloudFront distribution

**Automated Deployment (Future Enhancement)**
- GitHub Actions or AWS CodePipeline
- Automated testing and deployment
- Blue-green deployment strategy
- Rollback capabilities

### Environment Configuration

**Development Environment**
- Single EC2 instance
- RDS Single-AZ deployment
- Basic monitoring setup
- Cost-optimized configuration

**Production-Ready Enhancements**
- Multi-AZ RDS deployment
- Auto Scaling Groups for EC2
- Enhanced monitoring and alerting
- Backup and disaster recovery

## Scalability and Availability Considerations

### Current Architecture Limitations

**Single Points of Failure**
- Single EC2 instance for API
- Single AZ RDS deployment
- No automatic failover mechanisms

### Scalability Improvements

**Horizontal Scaling**
- Auto Scaling Groups for EC2 instances
- Application Load Balancer health checks
- Stateless application design
- Database read replicas

**Vertical Scaling**
- Instance type upgrades
- RDS instance scaling
- Storage capacity increases

### High Availability Enhancements

**Multi-AZ Deployment**
- RDS Multi-AZ for database failover
- EC2 instances across multiple AZs
- Cross-region backup strategies

**Performance Optimization**
- CloudFront caching strategies
- Database query optimization
- Connection pooling
- Lazy loading for large datasets

## Monitoring and Logging

### CloudWatch Integration

**Application Metrics**
- API response times and error rates
- Database connection metrics
- File upload success/failure rates
- User authentication metrics

**Infrastructure Metrics**
- EC2 CPU, memory, and disk utilization
- RDS performance metrics
- S3 request metrics and costs
- CloudFront cache hit ratios

**Custom Dashboards**
- Real-time application health
- Cost tracking and optimization
- User activity patterns
- System performance trends

### Logging Strategy

**Application Logs**
- Structured JSON logging
- Error tracking and alerting
- User activity audit trails
- Performance bottleneck identification

**AWS Service Logs**
- CloudFront access logs
- ALB access logs
- VPC Flow Logs (optional)
- CloudTrail for API calls

### Alerting and Notifications

**Critical Alerts**
- Application downtime
- Database connection failures
- High error rates (>5%)
- Unusual cost spikes

**Performance Alerts**
- Response time degradation
- High CPU/memory usage
- Storage capacity warnings
- Failed backup notifications

## Cost Optimization Approach

### Free Tier Utilization

**Eligible Services**
- EC2: 750 hours/month (t3.micro)
- RDS: 750 hours/month (db.t3.micro)
- S3: 5GB storage, 20,000 GET requests
- CloudFront: 50GB data transfer
- Lambda: 1M requests, 400,000 GB-seconds

### Cost Management Strategies

**Resource Optimization**
- Right-sizing EC2 instances
- S3 lifecycle policies for old files
- CloudFront caching optimization
- Reserved instances for predictable workloads

**Monitoring and Budgets**
- AWS Cost Explorer for usage analysis
- Billing alerts for budget thresholds
- Resource tagging for cost allocation
- Regular cost review and optimization

**Development Best Practices**
- Automated resource cleanup
- Development environment scheduling
- Spot instances for non-critical workloads
- Efficient database queries and indexing

### Estimated Monthly Costs

**Free Tier (First 12 Months)**
- EC2 t3.micro: $0 (within limits)
- RDS db.t3.micro: $0 (within limits)
- S3 storage: $0-5 (depending on usage)
- Data transfer: $0-10 (depending on traffic)
- **Total: $0-15/month**

**Post-Free Tier**
- EC2 t3.micro: ~$8.50/month
- RDS db.t3.micro: ~$12.60/month
- S3 and data transfer: ~$5-15/month
- **Total: ~$25-35/month**

## Future Enhancements

### Phase 2 Improvements

**Enhanced Security**
- AWS WAF for application firewall
- AWS Shield for DDoS protection
- AWS Secrets Manager for credential management
- Multi-factor authentication (MFA)

**Performance Optimization**
- ElastiCache for Redis caching
- Database read replicas
- CDN optimization strategies
- Image optimization and compression

### Phase 3 Advanced Features

**Serverless Migration**
- AWS Lambda for API functions
- API Gateway for request routing
- DynamoDB for NoSQL requirements
- Step Functions for workflow orchestration

**DevOps Integration**
- AWS CodePipeline for CI/CD
- AWS CodeBuild for automated testing
- Infrastructure as Code with Terraform
- Container deployment with ECS/Fargate

**Advanced Monitoring**
- AWS X-Ray for distributed tracing
- Custom CloudWatch metrics
- Log aggregation and analysis
- Performance profiling and optimization

### Microservices Evolution

**Service Decomposition**
- User management service
- File processing service
- Notification service
- Analytics and reporting service

**Event-Driven Architecture**
- Amazon SQS for message queuing
- Amazon SNS for notifications
- EventBridge for event routing
- Lambda functions for event processing

## Implementation Phases

### Phase 1: Core Infrastructure (Week 1)
- VPC and networking setup
- EC2 instance deployment
- RDS database configuration
- Basic security groups

### Phase 2: Application Development (Week 2)
- REST API implementation
- Database schema creation
- Frontend development
- Basic authentication

### Phase 3: Integration and Testing (Week 3)
- S3 integration for file uploads
- CloudFront configuration
- End-to-end testing
- Security hardening

### Phase 4: Monitoring and Optimization (Week 4)
- CloudWatch setup
- Performance optimization
- Documentation completion
- Cost analysis and optimization

This design provides a solid foundation for learning AWS fundamentals while building a practical web application. The architecture balances educational value with real-world applicability, ensuring students gain hands-on experience with core AWS services in a cost-effective manner.