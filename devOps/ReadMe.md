# DevOps

DevOps brings development and operations together to deliver software faster and more reliably.

## Why DevOps Exists

- **Culture:** Developers and operations teams share responsibility instead of blaming each other for issues in local or production environments.
- **Automation:** Automated testing and CI/CD pipelines reduce manual work and repeatable mistakes.
- **Measurement:** Teams track deployment frequency, errors, and other metrics to improve continuously.
- **Sharing:** Knowledge and responsibilities are shared across the team.

## Tools

- **Git:** A version control system for tracking and sharing code changes.
- **CI/CD:** Jenkins and GitHub Actions automatically build, test, and deploy applications.
- **Containerization:** Docker packages applications and Kubernetes manages containers at scale.
- **Cloud Providers:** AWS, Microsoft Azure, and Google Cloud Platform provide hosting and cloud services.

## AWS Services

- **EC2:** Virtual servers split physical servers into isolated virtual machines.
- **S3:** Object storage buckets for files and application data.
- **S3 Glacier:** Low-cost archive storage for data that is rarely accessed.
- **RDS:** Managed relational database service.
- **CloudWatch:** Monitors AWS resources and applications.
- **CloudTrail:** Records AWS account activity and API calls for auditing and logging.

## AWS Identity and Access Management (IAM)

- **Root Account:** The main AWS account with full access. It should be protected and used rarely.
- **Users:** Individual identities with AWS access.
- **Groups:** Collections of users with similar permissions.
- **Roles:** Temporary permissions for AWS services or users.
- **Policies:** JSON documents that define allowed or denied permissions.

## Servers and Applications

- **Nginx:** Acts as a load balancer and reverse proxy.
- **Reverse Proxy:** Sends requests to the correct application based on the URL path. For example, `/` can serve an HTML page, while `/api` can send requests to a server.
- **Volumes:** Storage that keeps permanent data even if a container or server is replaced.
- **PM2:** [PM2](https://pm2.io/) is a production process manager for Node.js applications. It keeps applications running, supports reloads, and manages processes.
