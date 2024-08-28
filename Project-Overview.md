# Project Overview
## Project Statement
The goal of this project is to create a simplified, yet secure, PKI framework that will help organizations ensure that only authorized employees and administrators will have access to privileged data and permissions. To accomplish this, we will be implementing a certificate-based authentication system that validates employees to allow them to view the department-specific databases they have access to.

> What is PKI? Public Key Infrastructure (PKI) includes a series of tools designed to enable the secure transmission of data/communication over potentially insecure networks. Specifically, through the encryption of Public/Private keys and the use of Digital Certificates, PKI ensures that Confidentiality, Integrity, Authenticity, and Accountability is maintained for data in transit.

## Security Solution Overview
We will use a series of tools to implement our security solution. These include AWS related services (S3, EC2 instances, AWS CLI, VPCs) as well as OpenSSL, Apache, MariaDB (mySQL), etc. 

Below is a rough diagram of how the security solution will work:

[Link to Diagram](https://drive.google.com/file/d/13hz8xOMwjxxNexFQAlW_DCkvq79JVKQl/view?usp=sharing)\
![Milestone 2_ System Design drawio (1)](https://github.com/user-attachments/assets/c3125595-69a9-43d8-93f3-3e0ae74a4db5)

However, due to restrictions on our AWS Learner Lab account we will be making the following changes:
1. Instead of AWS Private Certificate Authority and AWS KMS, will will be using OpenSSL to generate our certificate authority hierarchy as well as all necessary private/public keys.
2. AWS CloudTrail will not be used in our solution as we do not have access, but note that incorporating Cloudtrail would make this PKI solution more robust. 

Specific details regarding environment setup and detailed implementation will be under the [Project Implementations Wiki Page](https://github.com/StanleyChen6/CloudSecuritySolution/wiki/Project-Setup-and-Implementation)