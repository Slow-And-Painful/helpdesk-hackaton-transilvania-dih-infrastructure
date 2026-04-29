# AWS Deployment Guide

## Architecture overview

```
GoDaddy DNS (CNAME)
       │
   [ALB] ── HTTPS/443 ──► [ECS Fargate tasks] ──► [RDS Postgres 17]
                                  │
                          [S3 buckets × 3]
                          [SES v2]
                          [Secrets Manager]
                          [ECR]
```

**Stacks to deploy in order:**

| # | File | What it creates |
|---|------|-----------------|
| 1 | `01-vpc.yml` | VPC, public/private subnets, NAT Gateway |
| 2 | `02-security-groups.yml` | SGs for ALB, ECS, RDS |
| 3 | `03-rds.yml` | RDS Postgres 17 in private subnet |
| 4 | `04-s3-ses.yml` | 3 S3 buckets + SES identity |
| 5 | `05-ecr-secrets.yml` | ECR repository + Secrets Manager entries |
| 6 | `06-alb.yml` | ALB + ACM certificate (DNS-validated) |
| 7 | `07-ecs.yml` | ECS cluster, task definition, service, ASG |
| 8 | `08-cicd.yml` | CodePipeline + CodeBuild (optional, for CI) |

---

## Prerequisites

1. Install AWS CLI v2 and configure it:
   ```bash
   aws configure
   # Access key, secret, region: eu-central-1, output: json
   ```

2. Note your 12-digit AWS Account ID:
   ```bash
   aws sts get-caller-identity --query Account --output text
   ```

---

## Step 1 — Deploy VPC

```bash
aws cloudformation deploy \
  --stack-name tdih-vpc \
  --template-file infra/01-vpc.yml \
  --parameter-overrides ProjectName=tdih \
  --capabilities CAPABILITY_NAMED_IAM \
  --region eu-central-1
```

---

## Step 2 — Deploy Security Groups

```bash
aws cloudformation deploy \
  --stack-name tdih-security-groups \
  --template-file infra/02-security-groups.yml \
  --parameter-overrides ProjectName=tdih \
  --region eu-central-1
```

---

## Step 3 — Deploy RDS

Choose a strong password (min 16 chars). You'll only type it once — it gets stored in Secrets Manager.

```bash
aws cloudformation deploy \
  --stack-name tdih-rds \
  --template-file infra/03-rds.yml \
  --parameter-overrides \
    ProjectName=tdih \
    DBPassword="CHANGE_ME_MIN_16_CHARS" \
    DBInstanceClass=db.t3.medium \
    MultiAZ=false \
  --capabilities CAPABILITY_NAMED_IAM \
  --region eu-central-1
```

> RDS takes ~10 minutes to create. Wait for `CREATE_COMPLETE`.

### Enable pgvector extension

After RDS is up, connect to it and run:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

You'll need a bastion or temporary security group rule to connect. The easiest way for a first setup:

```bash
# Get RDS endpoint
aws cloudformation describe-stacks \
  --stack-name tdih-rds \
  --query "Stacks[0].Outputs[?OutputKey=='DBEndpoint'].OutputValue" \
  --output text

# Option A: Use AWS Cloud Shell (already in VPC-reachable context via SSM)
# Option B: Temporarily add your IP to the RDS security group, then remove it
```

### Run database migrations

From a machine that can reach the RDS endpoint:

```bash
POSTGRES_HOST=<rds-endpoint> \
POSTGRES_PORT=5432 \
POSTGRES_USER=tdih_admin \
POSTGRES_PASSWORD=<your-password> \
POSTGRES_DB=tdih \
npx drizzle-kit migrate
```

---

## Step 4 — Deploy S3 and SES

Use the last 6 digits of your account ID as `BucketSuffix` to make names globally unique.

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET_SUFFIX=${ACCOUNT_ID: -6}

aws cloudformation deploy \
  --stack-name tdih-s3-ses \
  --template-file infra/04-s3-ses.yml \
  --parameter-overrides \
    ProjectName=tdih \
    EmailFrom="noreply@yourdomain.com" \
    BucketSuffix=$BUCKET_SUFFIX \
  --region eu-central-1
```

### Verify your email domain for SES

1. Go to **AWS Console → SES → Verified identities**
2. Open `noreply@yourdomain.com`
3. Copy the 3 CNAME records (DKIM) shown there
4. Log in to **GoDaddy → DNS** and add those 3 CNAME records
5. Wait up to 72h (usually <1h) for SES to show "Verified"

### Request SES production access

By default SES is in sandbox (can only send to verified addresses).

1. Go to **SES → Account dashboard → Request production access**
2. Fill in the form — explain you're sending transactional email
3. Usually approved in 24h

---

## Step 5 — Create ECR repository and Secrets

```bash
aws cloudformation deploy \
  --stack-name tdih-ecr-secrets \
  --template-file infra/05-ecr-secrets.yml \
  --parameter-overrides \
    ProjectName=tdih \
    SessionSecret="$(openssl rand -base64 32)" \
    JWTSecret="$(openssl rand -base64 32)" \
    PasswordPepper="$(openssl rand -base64 32)" \
    GeminiApiKey="YOUR_GEMINI_API_KEY" \
  --capabilities CAPABILITY_NAMED_IAM \
  --region eu-central-1
```

> Save the generated secrets somewhere safe — Secrets Manager has them but you'll need the Gemini key from Google AI Studio.

### Push your first Docker image

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGION=eu-central-1
ECR_URI="${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com/tdih/app"

# Authenticate Docker to ECR
aws ecr get-login-password --region $REGION | \
  docker login --username AWS --password-stdin "${ACCOUNT_ID}.dkr.ecr.${REGION}.amazonaws.com"

# Build and push
docker build -t "${ECR_URI}:latest" .
docker push "${ECR_URI}:latest"
```

---

## Step 6 — Deploy ALB + Certificate

```bash
aws cloudformation deploy \
  --stack-name tdih-alb \
  --template-file infra/06-alb.yml \
  --parameter-overrides \
    ProjectName=tdih \
    DomainName="yourdomain.com" \
  --region eu-central-1
```

### Validate the ACM certificate

The certificate will be stuck in `PENDING_VALIDATION` until you add DNS records.

1. Go to **AWS Console → Certificate Manager**
2. Click the pending cert → expand the domain entries
3. You'll see 1-2 CNAME records to add
4. Log in to **GoDaddy → DNS** and add them
5. Wait up to 30 minutes for the cert to become `Issued`

> **Do not deploy the ECS stack until the cert shows `Issued`** — the HTTPS listener depends on it.

### Point your domain to the ALB

After the cert is issued, get the ALB DNS name:

```bash
aws cloudformation describe-stacks \
  --stack-name tdih-alb \
  --query "Stacks[0].Outputs[?OutputKey=='ALBDnsName'].OutputValue" \
  --output text
```

In **GoDaddy DNS**:
- Add a `CNAME` record: `@` → `<alb-dns-name>` (or use `www` if you prefer www-first)
- If you want the apex domain (`yourdomain.com`), GoDaddy supports `ALIAS/ANAME` records — use that pointing to the ALB DNS name

---

## Step 7 — Deploy ECS

Update the bucket name env vars in `07-ecs.yml` to match the actual bucket names from step 4, or pass them as parameters. The simplest approach: fetch them from the stack outputs and pass as env vars in the ECS task.

```bash
BUCKET_SUFFIX=$(aws sts get-caller-identity --query Account --output text | tail -c 7 | head -c 6)

aws cloudformation deploy \
  --stack-name tdih-ecs \
  --template-file infra/07-ecs.yml \
  --parameter-overrides \
    ProjectName=tdih \
    AppBaseUrl="https://yourdomain.com" \
    EmailFrom="noreply@yourdomain.com" \
    AWSRegion=eu-central-1 \
    Environment=production \
    DesiredCount=1 \
    MinCapacity=1 \
    MaxCapacity=4 \
  --capabilities CAPABILITY_NAMED_IAM \
  --region eu-central-1
```

After the stack creates, you need to add the bucket name env vars to the task definition. The cleanest way is to add them as `Environment` entries in `07-ecs.yml` after you know the bucket names:

```bash
# Get bucket names
aws cloudformation describe-stacks --stack-name tdih-s3-ses \
  --query "Stacks[0].Outputs" --output table
```

Then edit `07-ecs.yml` to add under `Environment`:
```yaml
- Name: TOOL_FILES_BUCKET_NAME
  Value: tdih-tool-files-XXXXXX
- Name: AI_KNOWLEDGE_BUCKET_NAME
  Value: tdih-ai-knowledge-XXXXXX
- Name: TOOL_FRONTEND_BUCKET_NAME
  Value: tdih-tool-frontend-XXXXXX
```

And redeploy the ECS stack.

### Verify the service is healthy

```bash
# Watch service events
aws ecs describe-services \
  --cluster tdih-cluster \
  --services tdih-service \
  --query "services[0].events[:5]"

# Check running tasks
aws ecs list-tasks --cluster tdih-cluster --service-name tdih-service

# Hit the health endpoint
curl https://yourdomain.com/api/health
```

---

## Step 8 (Optional) — Deploy CI/CD pipeline

```bash
aws cloudformation deploy \
  --stack-name tdih-cicd \
  --template-file infra/08-cicd.yml \
  --parameter-overrides \
    ProjectName=tdih \
    GitHubOwner="your-github-username" \
    GitHubRepo="hackaton-tdih-monolith" \
    GitHubBranch=main \
    GitHubOAuthToken="ghp_xxxxxxxxxxxxx" \
    Environment=production \
  --capabilities CAPABILITY_NAMED_IAM \
  --region eu-central-1
```

After this, every push to `main` will automatically build and deploy.

---

## Ongoing operations

### Deploy a new version manually

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
ECR_URI="${ACCOUNT_ID}.dkr.ecr.eu-central-1.amazonaws.com/tdih/app"

aws ecr get-login-password --region eu-central-1 | \
  docker login --username AWS --password-stdin "${ACCOUNT_ID}.dkr.ecr.eu-central-1.amazonaws.com"

docker build -t "${ECR_URI}:latest" .
docker push "${ECR_URI}:latest"

# Force ECS to pull new image
aws ecs update-service \
  --cluster tdih-cluster \
  --service tdih-service \
  --force-new-deployment
```

### Run DB migrations on new schema changes

SSH into a temporary task or use ECS Exec:

```bash
aws ecs execute-command \
  --cluster tdih-cluster \
  --task <task-id> \
  --container tdih-app \
  --interactive \
  --command "/bin/sh"
```

Then inside the container:
```bash
npx drizzle-kit migrate
```

Or better: add a migration step to your CodeBuild buildspec before the ECS deploy.

### View logs

```bash
aws logs tail /ecs/tdih --follow
```

### Update a secret

```bash
aws secretsmanager update-secret \
  --secret-id tdih/app/secrets \
  --secret-string '{"SESSION_SECRET":"new-value",...}'

# Then force redeploy to pick up new secret
aws ecs update-service --cluster tdih-cluster --service tdih-service --force-new-deployment
```

---

## Cost estimate (eu-central-1, minimal setup)

| Service | Config | ~Monthly cost |
|---------|--------|---------------|
| ECS Fargate | 1 task, 1vCPU/2GB, 730h | ~$35 |
| RDS Postgres | db.t3.medium, 20GB | ~$55 |
| ALB | 1 instance | ~$20 |
| NAT Gateway | 1 AZ | ~$35 |
| S3 | 10GB storage | ~$0.25 |
| SES | 1000 emails/mo | ~$0.10 |
| ECR | 1GB storage | ~$0.10 |
| Secrets Manager | 3 secrets | ~$1.20 |
| **Total** | | **~$147/mo** |

To reduce cost during development: use `db.t3.micro` for RDS (~$15), and keep `DesiredCount=1`.

---

## Troubleshooting

**ECS task keeps stopping:**
- Check logs: `aws logs tail /ecs/tdih --follow`
- Most common: missing env var, DB unreachable, or secret not found
- Verify secret ARNs are correct in the task definition

**Certificate stuck in PENDING_VALIDATION:**
- Double-check CNAME records in GoDaddy — GoDaddy sometimes strips the trailing dot from the record name
- Use `dig CNAME _xxxx.yourdomain.com` to verify propagation

**Cannot connect to RDS:**
- ECS SG must be the source in the RDS SG rule (check 02-security-groups.yml is deployed)
- Verify task is in the private subnet (not public)

**SES emails not delivering:**
- Check you requested production access (out of sandbox)
- Verify the `EmailFrom` address domain has DKIM records in GoDaddy
