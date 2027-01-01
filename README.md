# testing-unit# MERN Application Deployment on AWS using DevOps

A full-stack MERN login application containerized with Docker, deployed on AWS ECS Fargate, provisioned with Terraform, and automated with GitHub Actions CI/CD.

## Live Features

- Sign In page
- Username and password validation
- Protected Home page after successful login
- Welcome message with logged-in username
- Log out functionality
- Secure password hashing with bcrypt
- Error message for wrong username or password

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React, Vite, Nginx |
| Backend | Node.js, Express |
| Database | MongoDB, Mongoose |
| Containerization | Docker, Docker Compose |
| Container Registry | AWS ECR |
| Container Service | AWS ECS with Fargate |
| Infrastructure as Code | Terraform |
| CI/CD | GitHub Actions |
| AWS Authentication | OIDC |
| Logs and Monitoring | Amazon CloudWatch |
| Password Security | bcrypt |

## Architecture

```text
User
  |
  v
Load Balancer
  |
  v
Frontend Container (React + Nginx)
  |
  | /api/login
  v
Backend Container (Node.js + Express)
  |
  v
MongoDB
```

Frontend never talks directly to MongoDB. Only the backend talks to the database. This is the safe and correct way.

## Project Structure

```text
.
├── frontend/
│   ├── src/
│   ├── public/
│   ├── Dockerfile
│   ├── package.json
│   └── vite.config.js
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   ├── Dockerfile
│   └── package.json
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   ├── providers.tf
│   └── versions.tf
├── .github/
│   └── workflows/
│       └── deploy.yml
├── docker-compose.yml
└── README.md
```

## How Login Works

1. User enters username and password on the Sign In page.
2. Frontend sends the data to `POST /api/login`.
3. Backend receives the request through Express routes.
4. Login controller checks the user in MongoDB.
5. Password is compared with the bcrypt hash stored in the database.
6. If correct, backend sends a success response.
7. Frontend opens the Home page.
8. If wrong, frontend shows `Wrong username or password`.

## Run Locally with Docker Compose

Clone the repository:

```bash
git clone <your-repository-url>
cd <your-repository-name>
```

Start all containers:

```bash
docker compose up -d --build
```

Check running containers:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f
```

Open the application:

```text
http://localhost:3000
```

Stop all containers:

```bash
docker compose down
```

## Docker

### Frontend Image

Frontend uses a multi-stage Docker build:

- Stage 1 builds the React application using Node.js.
- Stage 2 copies the built `dist/` folder into Nginx.
- Final image contains only Nginx and the built website.
- This keeps the final image small and clean.

```bash
docker build -t my-frontend ./frontend
docker run -p 3000:80 my-frontend
```

### Backend Image

Backend image contains Node.js, backend code, and installed libraries.

```bash
docker build -t my-backend ./backend
docker run -p 5000:5000 my-backend
```

## Environment Variables

Create a `.env` file for local backend configuration:

```env
PORT=5000
MONGO_URI=mongodb://mongo:27017/testing-unit
JWT_SECRET=your_secret_key
```

Never commit `.env` files, passwords, JWT secrets, or AWS keys to GitHub.

## Terraform

Terraform is used to create AWS infrastructure through code instead of manual clicks in the AWS Console.

Resources created by Terraform:

- Frontend ECR repository
- Backend ECR repository
- ECS cluster
- ECS task definition
- ECS service
- IAM task execution role
- CloudWatch log groups
- Security groups and networking
- Load balancer

Run Terraform:

```bash
cd terraform
terraform fmt
terraform init
terraform validate
terraform plan
terraform apply
```

Show outputs:

```bash
terraform output
```

Delete infrastructure after testing:

```bash
terraform destroy
```

Never commit `terraform.tfstate` to GitHub.

## AWS ECR

Amazon Elastic Container Registry is used to store Docker images.

- Frontend repository stores frontend images.
- Backend repository stores backend images.
- Every image is tagged with the Git commit SHA.
- Old image versions remain available for rollback.

ECR only stores images. It does not run them.

## AWS ECS Fargate

Amazon Elastic Container Service runs the containers on AWS.

- ECS pulls images from ECR.
- Fargate manages the server infrastructure.
- Task definition defines image, CPU, memory, ports, environment variables, IAM role, and log group.
- ECS service keeps the required number of tasks running.
- If a task stops, ECS starts a new task automatically.

## CI/CD with GitHub Actions

GitHub Actions automates testing, building, and deployment.

Pipeline flow:

```text
Push code to main branch
        |
        v
Checkout repository
        |
        v
Test and build frontend/backend
        |
        v
Authenticate with AWS using OIDC
        |
        v
Login to Amazon ECR
        |
        v
Build frontend and backend Docker images
        |
        v
Tag images with commit SHA
        |
        v
Push images to ECR
        |
        v
Update ECS service
        |
        v
New containers start on ECS Fargate
```

OIDC is used for AWS authentication, so no permanent AWS access keys are stored in GitHub.

Required GitHub configuration:

| Name | Type | Purpose |
| --- | --- | --- |
| `AWS_ROLE_ARN` | Secret | IAM role used by GitHub Actions |
| `AWS_REGION` | Variable | AWS region |

## Problems Faced and Solutions

### 1. Login was failing

MongoDB was empty and no user existed in the database.

**Solution:** Created an admin user with a bcrypt-hashed password.

### 2. 502 Bad Gateway from frontend

Backend login worked through direct API testing, but frontend requests failed.

**Reason:** Nginx was forwarding requests to `127.0.0.1:5000`.

**Solution:** Changed the proxy address to `backend:5000`. Containers communicate by service name inside Docker and ECS networking, not by localhost.

### 3. No page after login

The application only had a login page.

**Solution:** Built a proper Sign In page and Home page with Welcome message and Log out button.

### 4. Old page after deployment

Browser was showing the cached version.

**Solution:** Hard refresh using `Ctrl + Shift + R`.

## Security Practices

- Passwords are hashed with bcrypt.
- `.env` files are not committed.
- AWS access keys are not stored in GitHub.
- GitHub Actions uses OIDC with temporary credentials.
- GitHub Actions IAM role and ECS execution role are separate.
- MongoDB port is not open to the public internet.
- SSH port is not open to the public internet.
- Docker images use unique commit SHA tags.
- Terraform state file is not committed.

## Screenshots

### GitHub Actions Pipeline

![GitHub Actions Pipeline](screenshots/pipeline.png)

### Home Page

![Home Page](screenshots/home.png)

## What I Learned

- MERN application architecture
- React frontend build process
- Express API routes, controllers, and models
- MongoDB and Mongoose
- Docker and multi-stage builds
- Docker Compose networking
- Terraform Infrastructure as Code
- AWS ECR image management
- AWS ECS Fargate deployment
- GitHub Actions CI/CD
- OIDC authentication
- IAM roles and security groups
- CloudWatch logs and debugging
- Step-by-step troubleshooting

## Future Improvements

- Add Sign Up page
- Add JWT-based session handling
- Add HTTPS with a custom domain
- Use MongoDB Atlas for permanent database storage
- Add automated tests
- Add health checks and alerts

## Author

**Zahra**

Built as a hands-on DevOps learning project using MERN, Docker, Terraform, AWS ECR, AWS ECS Fargate, and GitHub Actions.
