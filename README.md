# Pizza Ordering Web App: AWS CI/CD Deployment

A React-based pizza ordering web application deployed on AWS using an
automated CI/CD pipeline. Code changes pushed to GitHub are built and
deployed to two EC2 instances, while an Application Load Balancer
distributes incoming traffic.

## Technologies and AWS Services

- React, Vite, Node.js 22
- GitHub for source code
- AWS CodePipeline for CI/CD orchestration
- AWS CodeBuild for building the application
- AWS CodeDeploy for deployment
- Amazon S3 for pipeline artifacts
- Amazon EC2 and NGINX for hosting
- Application Load Balancer for traffic distribution

**AWS Region:** `us-east-1` (N. Virginia)

## Local Setup

**Requirements:** Git, Node.js, and npm.

```bash
git clone https://github.com/Muhammad-Waleed-Source/pizza-go.git
cd pizza-go
npm install
npm run dev
```

To create a production build:

```bash
npm run build
```

The generated website files are saved in the `dist/` directory.

## AWS Deployment

The project uses this deployment flow:

1.  Push code to the GitHub `main` branch.
2.  CodePipeline detects the update and starts the pipeline.
3.  CodeBuild installs dependencies and builds the React application.
4.  The build artifacts are stored in the pipeline's S3 artifact bucket.
5.  CodeDeploy deploys the files to both EC2 instances.
6.  NGINX serves the application, and the Load Balancer distributes user
    requests.

### Main AWS Resources

Resource Name

---

CodePipeline `Cloud-Project-Pipeline`
CodeBuild `Cloud-Build-Project`
CodeDeploy Application `Cloud-Project-App`
Deployment Group `Cloud-Project-Deployment-Group`
EC2 Instances `Cloud-Project-Server-1`, `Cloud-Project-Server-2`
Load Balancer `Cloud-Project-ALB`
Target Group `Cloud-Project-TG`

To deploy an update, run:

```bash
git add .
git commit -m "Update application"
git push origin main
```

Then check the pipeline in **AWS Console → CodePipeline →
Lab13-Pipeline**. The Source, Build, and Deploy stages should succeed.

## Deployment Configuration

The `appspec.yml` file copies the application files to `/var/www/html`
and restarts NGINX using `scripts/restart_nginx.sh`.

```yaml
version: 0.0
os: linux
file_exists_behavior: OVERWRITE
files:
  - source: /
    destination: /var/www/html
hooks:
  ApplicationStart:
    - location: scripts/restart_nginx.sh
      timeout: 300
      runas: root
```

Ensure the restart script exists in the repository and the CodeDeploy
agent is running on both EC2 instances.

## Networking and Testing

- The internet-facing Application Load Balancer accepts HTTP traffic
  on port 80.
- It forwards requests to the target group containing both EC2
  instances.
- EC2 instances allow HTTP traffic from the Load Balancer security
  group.
- The target group health check uses `/` and expects HTTP 200.

The project was tested by confirming that all CodePipeline stages
succeeded, both EC2 targets were healthy, and repeated requests to the
Load Balancer returned the application.

To test the endpoint:

```bash
curl -I http://Cloud-Project-ALB-1799006787.us-east-1.elb.amazonaws.com
```
## CI/CD Pipeline
<img width="1072" height="358" alt="image" src="https://github.com/user-attachments/assets/20b616d4-74b2-4313-bdba-45d343cbf4be" />



## Architecture Diagram
<img width="1536" height="1024" alt="Architecture Diagram" src="https://github.com/user-attachments/assets/b773a204-c672-403b-952b-d2be6f25040b" />


## Cost Considerations

AWS resources may incur charges, including EC2 instances, Load
Balancers, and data transfer. Free Tier eligibility and credits depend
on account terms. After completing the project, delete project resources
that are no longer needed and review the AWS Billing dashboard. Do not
delete shared networking resources or IAM resources used by other
projects.

---

**Project Domain:** Cloud Computing\
**Subdomain:** DevOps and CI/CD Automation

