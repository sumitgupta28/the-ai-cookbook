# AWS Deployment Strategy

> Status: Planned — not yet implemented.

## Architecture

- **Frontend:** React single-page application hosted from S3 and delivered through CloudFront.
- **API:** FastAPI container deployed to ECS and exposed through an Application Load Balancer on port 8000.
- **Database:** Private RDS PostgreSQL instance with pgvector enabled on port 5432.
- **Chat provider:** Anthropic API. Store `ANTHROPIC_API_KEY` in AWS Secrets Manager and provide it to the API task through its task role.
- **Images:** Store the API container image in Amazon ECR.

Keep the database private. Permit inbound database traffic only from the API service security group. Terminate public HTTPS at CloudFront and/or the load balancer, and configure the API's CORS allowlist for the deployed frontend origin.

## Application configuration

Configure the API task with the database connection settings, `ANTHROPIC_API_KEY`, and `APP_CORS_ORIGINS`. The frontend must be built with `REACT_APP_API_BASE_URL` set to the deployed API URL. For local development, the API defaults to `http://localhost:8000`.

The application currently supports Anthropic for chat generation. Switching to Amazon Bedrock would require adding and testing a backend provider implementation before changing the deployment configuration.

## Infrastructure outline

An infrastructure-as-code deployment can define:

- VPC, subnets, routing, and security groups
- ECS cluster, API task definition, and service
- Application Load Balancer and health checks
- ECR repository for the API image
- RDS PostgreSQL with pgvector
- Secrets Manager entry for the Anthropic API key and database credentials
- S3 bucket and CloudFront distribution for the frontend
- IAM task roles scoped to required image, secret, and logging access

Choose instance sizes, availability zones, backups, and scaling limits based on expected usage and AWS pricing at deployment time. Do not rely on free-tier eligibility as a cost guarantee.

## CI/CD outline

1. Run backend tests and the frontend test/build steps.
2. Build and push the API image to ECR.
3. Update the ECS service to the new image.
4. Build the React app with the deployed API URL and publish its static files to S3.
5. Invalidate the CloudFront cache after publishing.

Keep production credentials in GitHub Actions secrets or an OIDC-backed AWS role; do not commit credentials to the repository.
