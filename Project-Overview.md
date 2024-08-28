# Project Overview
## Project Statement
The goal of this project is to create a simplified, yet secure, PKI framework that will help organizations ensure that only authorized employees and administrators will have access to privileged data and permissions. To accomplish this, we will be implementing a certificate-based authentication system that validates employees to allow them to view the department-specific databases they have access to.

> What is PKI? Public Key Infrastructure (PKI) includes a series of tools designed to enable the secure transmission of data/communication over potentially insecure networks. Specifically, through the encryption of Public/Private keys and the use of Digital Certificates, PKI ensures that Confidentiality, Integrity, Authenticity, and Accountability is maintained for data in transit and/or storage.

## Security Solution Overview
We will use a series of tools to implement our security solution. These include AWS related services (S3, EC2 instances, AWS CLI, VPCs) as well as OpenSSL, Apache, MariaDB (mySQL), etc. 

Below is a diagram of how the security solution will work:

[Link to Diagram](https://drive.google.com/file/d/13hz8xOMwjxxNexFQAlW_DCkvq79JVKQl/view?usp=sharing)\
![Milestone 2_ System Design drawio (1)](https://github.com/user-attachments/assets/8653ecdc-087f-45ee-bf80-48459a2046fb)

Here is a brief description of the process:
1. Create VPC environment
2. Set up Certificate Authority
3. Set up Sign-in server with mySQL database 
4. Assign Client/server certificates
5. Certificate-based authentication solution on ec2 server (We will focus on the server authenticating the client. To allow for clients authenticating the server, perhaps we could create a browser app/extension that would perform a similar process to what our current solution does, but with the server certificate instead.


Specific details regarding environment setup and detailed implementation will be under the [Project Implementations Wiki Page](https://github.com/StanleyChen6/CloudSecuritySolution/wiki/Project-Setup-and-Implementation)