# Assignment: AWS 3-Tier Architecture: From Basic to Production-Ready
# Module: AWS VPC & 3-Tier Application Deployment


# Part A: Basic 3-Tier Architecture (Public + Private Subnets)

## Architecture Diagram

The following diagram illustrates the basic three-tier architecture deployed inside a custom AWS VPC. The frontend is publicly accessible, while the backend and database are deployed in private subnets.

![Basic AWS 3-Tier Architecture](screenshots/diagram/01-diagram.png)

### Architecture Overview

The application consists of three independent tiers:

| Tier | AWS Resource | Network Placement |
|---|---|---|
| Frontend | EC2 + Nginx | Public Subnet |
| Backend | EC2 + Application API | Private Subnet |
| Database | Amazon RDS | Private Subnet |

**Application Traffic Flow:**

1. Users access the application through the frontend EC2 public IP.
2. Nginx serves the frontend application.
3. Frontend communicates with the backend through its private IP.
4. Backend connects to the RDS database using its private endpoint.
5. NAT Gateway provides outbound internet connectivity to private resources.

---

## 1. Amazon VPC (Virtual Private Cloud)

Amazon VPC provides an isolated virtual network inside AWS where we can launch and manage cloud resources.

For this three-tier application, I created a custom VPC instead of using the default VPC. A custom VPC gives us control over IP addressing, subnet design, routing, gateways and network security.

It allows us to separate the frontend, backend and database into different network layers.

**AWS Console Evidence:**

![AWS VPC Configuration](screenshots/TASK-A/01-vpc.png)

---

## 2. Public and Private Subnets

A subnet is a logical division of an AWS VPC IP address range.

I divided the VPC into public and private subnets based on the role of each application tier.

### Public Subnet

The public subnet contains resources that need to be directly reachable from the internet.

In this architecture, the frontend EC2 instance is deployed in the public subnet because users need to access the application through its public IP address.

### Private Subnet

The private subnet contains resources that should not be directly accessible from the public internet.

The backend EC2 instance and RDS database are placed in private subnets to reduce their exposure to external traffic.

This separation provides an additional layer of network security.

**Subnet Configuration Evidence:**

![VPC Subnets](screenshots/TASK-A/02-subnets.png)




## 3. Internet Gateway (IGW)

An Internet Gateway is an AWS-managed component that allows communication between a VPC and the public internet.

I attached an Internet Gateway to my custom VPC.

The public subnet uses a route table containing a default route (`0.0.0.0/0`) pointing to the Internet Gateway.

This allows the frontend EC2 instance to communicate with the internet when it has a public IPv4 address and the appropriate security group rules.

**Internet Gateway Evidence:**

![Internet Gateway](screenshots/TASK-A/03-igw.png)

---

## 4. Route Tables and Traffic Routing

Route Tables control how network traffic moves between subnets, gateways and other network destinations.

In this architecture:

- The public route table contains a default route to the Internet Gateway.
- The private route table uses the NAT Gateway as its default route for outbound internet access.
- Local VPC routes allow communication between resources inside the VPC.

Route tables help ensure that public and private resources follow the intended network paths.

-mainly i deployed backend and database  here was 2 private subnet .

![private routes and 2 private subnet](screenshots/TASK-A/05-private-routes.png)


---

## 5. Frontend Deployment in the Public Subnet

The frontend application was deployed on an EC2 instance inside the public subnet.

I configured the frontend server with Nginx to serve the application to internet users.

The EC2 instance has a public IPv4 address, which allows users to access the application through their browsers.

The frontend communicates with the backend API using the backend's private IP address.

**Frontend Deployment Evidence:**

![Public Frontend EC2](screenshots/TASK-A/08-public-frontend.png)

---

## 6. Backend Deployment in the Private Subnet

The backend application runs on a separate EC2 instance inside the private subnet.

The backend handles application logic and API requests received from the frontend.

Unlike the frontend, the backend does not require a public IP address because users do not connect to it directly.

The frontend communicates with the backend through its private IP address.

This architecture prevents direct public internet access to the backend server and reduces the application's attack surface.


---

## 7.  Database in the Private Subnet

Amazon Relational Database Service (RDS) is a managed database service provided by AWS.

I used Amazon RDS as the database layer of the three-tier application.

The database is deployed in private subnets and configured to remain inaccessible directly from the public internet.

The backend application communicates with RDS using its private database endpoint.

The database security group allows inbound database traffic only from the backend security group.

Keeping the database private protects sensitive application data and prevents unauthorized direct database access.

---

## 8. NAT Gateway

A NAT Gateway allows resources inside a private subnet to initiate outbound connections to the internet without allowing unsolicited inbound internet connections.

I deployed the NAT Gateway in the public subnet and configured the private route table to send internet-bound traffic through it.

This allows private EC2 instances to:

- Download operating system updates.
- Install required application packages.
- Access external repositories.
- Communicate with required external services.

The NAT Gateway does not make private instances directly accessible from the public internet.

**NAT Gateway Evidence:**

![NAT Gateway](screenshots/TASK-A/06-nat.png)

---

## 9. Security Groups

Security Groups act as virtual firewalls that control inbound and outbound traffic for AWS resources.

I used separate security groups for the different application tiers to enforce controlled communication.

### Frontend Security Group

- HTTP (Port 80): Allowed from the internet.
- HTTPS (Port 443): Allowed from the internet when HTTPS is configured.
- Application access: Restricted according to the frontend server requirements.

### Backend Security Group

- Application API port: Allowed only from the frontend security group.
- Direct public internet access: Not allowed.

### Database Security Group

- PostgreSQL (Port 5432): Allowed only from the backend security group.
- Direct public database access: Not allowed.

Using separate security groups ensures that each tier receives only the traffic it requires.

**Security Group Evidence:**


![Security Group Rules](screenshots/TASK-A/07-sg.png)

---

## Part A Summary

In this basic three-tier architecture, I separated the frontend, backend and database into independent network layers using an AWS custom VPC.

The frontend was deployed in a public subnet to provide internet access to users. The backend and RDS database were deployed in private subnets to prevent direct public access.

An Internet Gateway provided internet connectivity to the public subnet, while a NAT Gateway allowed private resources to initiate outbound internet connections.

Separate Security Groups controlled communication between the application tiers.


---


# Part B: Production-Ready 3-Tier Architecture (Fully Private with Load Balancer)

## 1. Why Was the Frontend Moved to a Private Subnet?

In the basic architecture, the frontend application was deployed on a public EC2 instance and users accessed it directly through its public IP address.

In the production-ready architecture, the frontend was moved to a private subnet and an internet-facing Application Load Balancer (ALB) was introduced in the public subnets.

This approach improves security because users can no longer directly access the frontend EC2 instance from the internet.

The main benefits are:

- Frontend EC2 instances do not need public IP addresses.
- Direct internet access to application servers is restricted.
- The ALB provides a single public entry point.
- Incoming requests are forwarded only to registered targets.
- Health checks help identify unhealthy application instances.
- Security rules can be managed centrally through Security Groups.

## 2. AWS Load Balancer

AWS Elastic Load Balancing distributes incoming network traffic across registered targets.

It helps applications handle incoming requests and improves scalability and availability when multiple healthy targets are configured.

### Application Load Balancer (ALB)

An Application Load Balancer operates at Layer 7 (Application Layer) of the OSI model.

It supports HTTP and HTTPS traffic and can route requests based on URL paths, hostnames and HTTP rules.

It is suitable for web applications and REST APIs.

![application load balancer](screenshots/TASK-B/01-application-load-balancer.png)

## 3. How the Application Load Balancer Was Configured

The Application Load Balancer was deployed in the public subnets of the custom VPC.

It acts as the public entry point through which users access the application.

The ALB configuration includes:

| Configuration | Value |
|---|---|
| Load Balancer Type | Application Load Balancer |
| Scheme | Internet-facing |
| IP Address Type | IPv4 |
| VPC | Existing Custom VPC |
| Subnets | Public Subnets |
| Listener | HTTP Port 80 |
| Security Group | ALB Security Group |
| Default Action | Forward to Frontend Target Group |

At least two public subnets in different Availability Zones are selected for the ALB.

For secure production access, HTTPS on port 443 can also be configured using an AWS Certificate Manager certificate.

![traffic only received from public by alb-sg](screenshots/TASK-B/02-sgs.png)

## 4. What Are Target Groups and How Were They Configured?

A Target Group is a logical group of registered resources to which a Load Balancer forwards incoming requests.

For this application, I created a Frontend Target Group and registered the private frontend EC2 instance as its target.

### Frontend Target Group Configuration

| Configuration | Value |
|---|---|
| Target Type | Instances |
| Protocol | HTTP |
| Port | 80 |
| Registered Target | Private Frontend EC2 |
| Health Check Protocol | HTTP |
| Health Check Path | / |

The ALB forwards incoming requests to the Frontend Target Group.

The target group performs health checks to determine whether the frontend instance is healthy.

If the frontend instance becomes unhealthy, the ALB can stop sending normal application traffic to that target.

Since Nginx handles API requests and forwards them to the backend using its private IP address, a separate backend target group is not required in this architecture.

![application target frontend](screenshots/TASK-B/03-target-group.png)

## 5. Deployment of Frontend, Backend and Database in Private Subnets

All three application tiers are deployed inside private subnets.

Frontend Tier

The React frontend is deployed on a private EC2 instance.

Nginx serves the production frontend build from the dist directory.

The frontend EC2 instance does not require a public IP address.

Only the ALB Security Group is allowed to access the frontend on HTTP port 80.

Backend Tier

The existing backend EC2 instance is reused inside the private application subnet.

The Node.js backend runs on port 3000 and is managed using PM2.

The backend does not accept direct public internet connections.

Only traffic from the Frontend Security Group is allowed on TCP port 3000.

Nginx forwards API requests to the backend through its private IP address.

Database Tier

The existing Amazon RDS PostgreSQL database is reused inside the private database subnet.

Its configuration includes:

Database Engine: PostgreSQL

Database Port: 5432

Publicly Accessible: No

Private DB Subnet Group

Database Security Group

Only the Backend Security Group is allowed to connect to RDS on TCP port 5432.

This prevents users from accessing the database directly.

# User → ALB → Target Group → Frontend → Backend → Database

# Part C: Comparison & Reflection

## 1. Comparison Between Basic and Production-Ready Architecture

The Basic 3-Tier Architecture and the Production-Ready 3-Tier Architecture have different approaches to security, scalability, availability and cost.

The basic architecture is easier to deploy and manage, while the production-ready architecture provides better network isolation and supports more advanced traffic management.


### Security

In the basic architecture, the frontend EC2 instance is placed in a public subnet and accessed directly through its public IP address.

Although the backend and database are private, the frontend server remains directly exposed to the internet.

In the production-ready architecture, the frontend is moved to a private subnet and users access the application through the public Application Load Balancer.

This reduces direct public exposure of application servers and provides better control over incoming traffic through Security Groups.

### Scalability

The basic architecture has limited scalability when the application uses only one frontend instance.### Scalability

The basic architecture has limited scalability when the application uses only one frontend instance.

In the production architecture, an ALB can distribute incoming requests across multiple frontend instances.

Additional frontend instances can be registered with the Target Group, and an Auto Scaling Group can be introduced to adjust capacity based on application demand.


In the production architecture, an ALB can distribute incoming requests across multiple frontend instances.

Additional frontend instances can be registered with the Target Group, and an Auto Scaling Group can be introduced to adjust capacity based on application demand.

### Availability

In the basic architecture, a single EC2 instance failure can make the corresponding application tier unavailable.

The production architecture can improve availability through ALB health checks, multiple frontend instances and deployment across multiple Availability Zones.

However, a load balancer alone does not guarantee high availability. Multiple healthy application instances needed to serve.

## 2. Which Architecture Would I Choose for a Real Production Application?

For a real production application, I would choose the Production-Ready 3-Tier Architecture.

My main reason is that production applications need more than basic functionality. They must also provide security, availability, scalability and reliable traffic management.

The production-ready architecture offers several advantages:

1. The frontend, backend and database remain inside private subnets.
2. The Application Load Balancer provides a controlled public entry point.
3. Security Groups restrict communication between different application tiers.
4. Target Groups and health checks help route traffic to healthy application instances.
5. Multiple Availability Zones and additional application instances can improve availability.
6. The architecture can be extended with Auto Scaling, HTTPS, AWS WAF and other production services.


## 3. Challenges Faced During Deployment

One of the challenges I faced during deployment was connecting to a private EC2 instance using AWS Systems Manager (SSM) Session Manager.

The SSM Agent reported a connection timeout while trying to communicate with the AWS Systems Manager endpoint.

The error indicated that the EC2 instance could not establish an HTTPS connection to the SSM endpoint on port 443.

### Root Cause Investigation

I investigated the following areas:

- EC2 instance state and instance profile.
- IAM role and AmazonSSMManagedInstanceCore policy.
- Private subnet route table.
- NAT Gateway availability.
- VPC Interface Endpoints.
- Security Group outbound rules.
- Network connectivity to the SSM endpoint.

The investigation showed that the private instance did not have a working network path to the Systems Manager endpoint. The VPC also did not have the required SSM Interface Endpoints configured.

### How I Would Solve This Problem

I,am not facing any problem.Because our Sarowar sir repo is ready to eat.
But i understood what our honourable teacher do in readme.md file. And also architecture.
so i decide i properly practice myself whitout our teacher guide.full fresh application.

### Lessons Learned

Through these deployment activities, I learned that building an application is only one part of cloud infrastructure management.

A successful AWS deployment also requires correct VPC networking, routing, Security Groups, IAM permissions, private connectivity, monitoring and cost management.

Understanding how these services work together is important for building secure and maintainable production applications.
