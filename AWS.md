## What is AWS?
   AWS (Amazon Web Services) is a comprehensive cloud computing platform provided by Amazon. It offers a variety of on-demand services such as computing power, storage, and databases, as well as machine learning, analytics, and networking. AWS allows businesses to scale and innovate without needing to manage physical servers or other infrastructure.

## What is IAM?
   IAM (Identity and Access Management) is an AWS service that allows you to manage users, groups, and permissions for accessing AWS resources. With IAM, you can control who has access to your resources and what actions they can perform.

## What is S3?
   S3 (Simple Storage Service) is an object storage service in AWS that provides highly scalable and durable storage for a wide range of data types, including documents, images, and backups. It is often used for data archiving, website hosting, and disaster recovery.

## What is RDS?
   RDS (Relational Database Service) is a managed database service provided by AWS that supports various database engines such as MySQL, PostgreSQL, Oracle, SQL Server, and MariaDB. RDS handles database administration tasks such as backups, patch management, and scaling.

## What is EC2?
   EC2 (Elastic Compute Cloud) is a scalable computing service that allows users to rent virtual servers, known as instances, to run applications and services. EC2 provides various instance types optimized for different use cases, such as computing power, memory, or storage.

## What is VPC?
   VPC (Virtual Private Cloud) is a networking service that lets you create a logically isolated network within AWS. You can define your own IP address range, create subnets, set up route tables, and configure network gateways to control traffic flow and security.

## What is CloudWatch?
   CloudWatch is a monitoring and observability service for AWS resources and applications. It collects and tracks metrics, logs, and events, allowing you to monitor the performance of your applications and set alarms to respond to changes in resource utilization or performance.

## What is EC2 AutoScaling?
   EC2 AutoScaling automatically adjusts the number of EC2 instances in your application based on defined conditions, such as traffic load or CPU utilization. This helps maintain application performance and availability while optimizing costs.

## What is CloudFront?
   CloudFront is a Content Delivery Network (CDN) service that delivers web content, such as static files and dynamic content, to users with low latency and high transfer speeds. It uses a network of edge locations around the world to cache and distribute content.

## What is AMI?
    AMI (Amazon Machine Image) is a pre-configured template used to create EC2 instances. It includes the operating system, application server, and applications needed to launch an instance. AMIs allow for easy and consistent deployment of instances.

## Name some Security Services in AWS:
    - AWS Shield (DDoS protection)
    - AWS WAF (Web Application Firewall)
    - AWS Secrets Manager (secure storage of secrets)
    - AWS KMS (Key Management Service)
    - AWS GuardDuty (threat detection)
    - AWS Security Hub (security posture management)
    - AWS IAM (Identity and Access Management)

## Types of Load Balancers:
    **Classic Load Balancer (CLB)**
    **Application Load Balancer (ALB)**
    **Network Load Balancer (NLB)**
    **Gateway Load Balancer (GWLB)**

## Difference between Classic & Application Load Balancer:
    - **Classic Load Balancer (CLB)**: Operates at both the request level (Layer 7) and connection level (Layer 4). It is suitable for simple load balancing needs and supports basic TCP/HTTP/HTTPS load balancing.
    - **Application Load Balancer (ALB)**: Operates at the request level (Layer 7) and offers advanced routing capabilities, including host-based and path-based routing, and support for WebSockets and HTTP/2. It is ideal for modern, microservices-based applications.

## What is EFS?
    EFS (Elastic File System) is a fully managed file storage service for use with AWS Cloud services and on-premises resources. It provides a scalable, elastic file system that grows and shrinks automatically as files are added or removed, and it supports concurrent access from multiple EC2 instances.

## Difference between EBS & EFS:
    - **EBS (Elastic Block Store)**: Provides block-level storage that is attached to a single EC2 instance. It is designed for use as a hard drive for an EC2 instance, offering low-latency performance and high throughput. Data is not shared across instances unless explicitly configured (e.g., using EBS snapshots).
    - **EFS (Elastic File System)**: Provides file-level storage that can be accessed concurrently by multiple EC2 instances. It is suitable for applications requiring shared access to a file system and supports NFS protocol.

## S3 Lifecycle Policy:
    S3 Lifecycle Policies allow you to automate the process of managing your objects in S3. You can define rules to transition objects to different storage classes (e.g., from S3 Standard to S3 Glacier) or to delete them after a certain period. This helps manage costs and optimize storage.

## Static Website Hosting Using S3:
    S3 can be used to host static websites by uploading HTML, CSS, and JavaScript files to an S3 bucket and configuring the bucket for static website hosting. You set up an index document (e.g., `index.html`) and an error document, and then configure permissions to make the content publicly accessible.

## Describe your project architecture:
    This question typically requires specifics about the architecture of a particular project. In general, a project architecture might involve various AWS services, such as:
    - **EC2 instances** for application hosting
    - **RDS** for database management
    - **S3** for object storage
    - **CloudFront** for content delivery
    - **VPC** for network isolation and security
    - **ALB** for load balancing
    - **CloudWatch** for monitoring and logging

## What is a private subnet and a public subnet?
    - **Public Subnet**: A subnet that has a route to the internet via an Internet Gateway (IGW). Resources in a public subnet can directly access the internet.
    - **Private Subnet**: A subnet that does not have a direct route to the internet. Resources in a private subnet require a NAT Gateway or NAT instance in a public subnet to access the internet.

## What is a NAT Gateway?
    A NAT Gateway is a managed service that allows instances in a private subnet to access the internet for outbound traffic while keeping them unreachable from the internet. It is used for scenarios where private instances need to download updates or access external services.

## Can we mount S3 on an EC2 instance?
    Directly mounting S3 as a file system on an EC2 instance isn't natively supported, but you can use tools like [s3fs](https://github.com/s3fs-fuse/s3fs-fuse) or [AWS DataSync](https://aws.amazon.com/datasync/) to achieve similar functionality. Alternatively, you can use AWS SDKs or the AWS CLI to interact with S3.

## What are routing policies in Route 53?
    Routing policies in Route 53 help control how DNS queries are answered. Common routing policies include:
    - **Simple Routing**: Routes traffic to a single resource.
    - **Weighted Routing**: Distributes traffic based on weights assigned to different resources.
    - **Latency-Based Routing**: Routes traffic to the region with the lowest latency.
    - **Failover Routing**: Routes traffic to a primary resource, with failover to a secondary resource if the primary is unhealthy.
    - **Geolocation Routing**: Routes traffic based on the geographic location of the user.
    - **Geoproximity Routing**: Routes traffic based on geographic location and resource proximity (requires Traffic Flow).
    - **Multi-Value Answer Routing**: Returns multiple IP addresses for a single domain name.

## What is a Security Group?
    A Security Group is a virtual firewall for controlling inbound and outbound traffic to AWS resources, such as EC2 instances. It operates at the instance level and allows you to define rules based on IP protocols, ports, and source/destination IP addresses.

## What is the Port Number of NFS?
    The default port number for NFS (Network File System) is 2049.