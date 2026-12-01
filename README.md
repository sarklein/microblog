# Microblog on AWS

I deployed an open-source Flask app to AWS using ECS Fargate, an Application Load Balancer, and an RDS MySQL database. I set everything up by hand in the console. Next I'll rebuild it with Terraform.

I built this project to learn how the pieces of a real cloud deployment fit together: networking, database, secrets, container service, and monitoring. After going through each area in my coursework and tutorials, I wanted to practice the overall setup to get comfortable with the tools.

The app is Miguel Grinberg's Microblog ([original repo](https://github.com/miguelgrinberg/microblog)), not mine. It's released under the MIT License, copyright Miguel Grinberg, and his LICENSE file is kept in this repo. The only thing I changed in the app was the Dockerfile. All of the AWS setup is mine.

<!-- 📸 PICTURE 1: the app loaded from the load balancer URL -->
![Microblog running on AWS](docs/images/01-app-running.png)

## How it's set up

- A VPC with two public and two private subnets across two availability zones.
- The load balancer and the Fargate task are in the public subnets. The database is in the private subnets and isn't publicly accessible.
- The app's Docker image is in ECR. The task runs one container on port 5000.
- The database URL and the Flask secret key are in Secrets Manager and get passed to the container when it starts.
- Each security group only accepts traffic from the one in front of it: internet to load balancer on 80, load balancer to app on 5000, app to database on 3306.
- Container logs go to CloudWatch. An alarm watches the healthy target count and emails me through SNS.

<!-- 📸 PICTURE 2: VPC resource map -->
![VPC resource map](docs/images/02-vpc-resource-map.png)

<!-- 📸 PICTURE 3: the security group inbound rules -->
![Load balancer security group](docs/images/03a-sg-load-balancer.png)
![App security group](docs/images/03b-sg-app.png)
![Database security group](docs/images/03c-sg-db.png)

<!-- 📸 PICTURE 4: the task definition JSON showing DATABASE_URL and SECRET_KEY under "secrets" -->
![Task definition secrets](docs/images/04-task-definition-secrets.png)

## Choices

I put the Fargate task in a public subnet because private subnets would need a NAT gateway, which costs money every hour. The task's security group only lets the load balancer in, so I was fine with that for a practice project. For a real app I'd use private subnets.

I also used one task and one database instance to keep costs down, so it isn't highly available.

## Does it work

The service runs one task and the target shows healthy.

<!-- 📸 PICTURE 5: target group with the target Healthy -->
![Healthy target](docs/images/05-target-healthy.png)

I also registered a user, stopped the task so ECS started a new one, and logged back in. The data was still there, so it's stored in RDS and not inside the container.

To test the alarm I set the service to zero tasks. The alarm went to "In alarm" and I got the email. Then I set it back to one.

<!-- 📸 PICTURE 6: CloudWatch alarm in the "In alarm" state -->
![Alarm firing](docs/images/06-alarm-in-alarm.png)

<!-- 📸 PICTURE 7: the alert email -->
![Alert email](docs/images/07-alert-email.png)

The startup logs show the database migrations running against MySQL, so the app is using RDS and not the SQLite fallback.

![Logs showing MySQL](docs/images/08-logs-mysql.png)

## What went wrong

- **Docker build failed.** The Dockerfile used `python:slim`, which pulled a Python version too new for a couple of the pinned packages, so they tried to compile and failed. I pinned the image to `python:3.11-slim`.
- **The task kept failing its health check.** I had put the secret ARNs in the task definition's `environment` section, so the app got the ARN text instead of the actual values. Moving them to `secrets` fixed it.
- **A subnet was in the wrong availability zone.** I saw it in the VPC resource map and recreated it, since RDS needs two zones.

## What I'd change

- Put the tasks in private subnets.
- Add HTTPS and a domain name.
- Run RDS in Multi-AZ and use at least two tasks.
- Rebuild it all in Terraform.

## Cost

About $2.50 so far over the few days I had it running. The load balancer, database, and Fargate task all bill by the hour. When I'm not working on it I stop the database and set the service to 0 tasks.

**Tech:** AWS (VPC, ECS Fargate, ALB, RDS MySQL, Secrets Manager, ECR, IAM, CloudWatch, SNS, CloudShell), Docker, Flask


## Rebuilding it with Terraform

The `terraform/` folder builds the whole stack from scratch: the VPC with public and private subnets, three security groups, the RDS MySQL database, two secrets in Secrets Manager (Terraform generates the passwords), an ECR repository, the ECS Fargate cluster and service, the load balancer, and a CloudWatch alarm that emails me through SNS.

### What you need first

- An AWS account and the AWS CLI (v2)
- Terraform
- Docker, to build and push the app image
- The region is `us-east-2`

### Steps

1. **Sign in to AWS** and check that it worked:
```
   aws login
   aws sts get-caller-identity
```

2. **Go to the Terraform folder** and set your email for the alarm. This file is in `.gitignore`, so it won't be committed:
```
   cd terraform
   echo 'alert_email = "you@example.com"' > terraform.tfvars
```

3. **Initialize and check the plan:**
```
   terraform init
   terraform plan
```

4. **Create the image repository first.** The ECS service needs an image to start, so create the ECR repository on its own: [CONFIRM THE RESOURCE NAME]
```
   terraform apply -target=aws_ecr_repository.app
```

5. **Build and push the app image** from the Microblog folder. Replace `<account-id>` with your AWS account number:
```
   aws ecr get-login-password --region us-east-2 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-2.amazonaws.com
   docker build --platform linux/amd64 -t <account-id>.dkr.ecr.us-east-2.amazonaws.com/microblog:latest .
   docker push <account-id>.dkr.ecr.us-east-2.amazonaws.com/microblog:latest
```

6. **Create everything else.** This takes about 10 to 15 minutes, mostly waiting for the database:
```
   terraform apply
```
   Type `yes` when asked. AWS also sends a confirmation email for the alarm. Click the link in it, or the alerts won't arrive.

7. **Open the app.** [CONFIRM THE OUTPUT NAME]
```
   terraform output alb_url
```
   Paste that address into your browser. It may take a minute or two for the target to show healthy.

8. **Test the alarm (optional).** Set the service to zero tasks in the ECS console, or with the CLI, and wait for the email. Then set it back to one.

### Tearing it down

```
terraform destroy
```

This removes everything, including the ECR repository and the image in it, so you'll push the image again next time (step 5). Secrets are deleted right away, so the same names can be reused on the next build.

### Cost and state

The load balancer, database, and Fargate task all bill by the hour, so destroy the stack when you're done. Terraform keeps its state in a local file, which includes the generated database password, so it's in `.gitignore` and should never be committed. For a team, I'd use remote state in S3 with locking.