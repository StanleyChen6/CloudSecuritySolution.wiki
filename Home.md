# COSC 55 Project: Cloud Security Solution Wiki

***

## Milestone 1
### 1. Cloud Security Topic: Public Key Infrastructure
> Public Key Infrastructure (PKI) includes a series of tools designed to enable the secure transmission of data/communication over potentially insecure networks. Specifically, through the encryption of Public/Private keys and the use of Digital Certificates, PKI 
ensures that Confidentiality, Integrity, Authenticity, and Accountability is maintained for data in transit.

**Encryption of Public/Private keys:**

&nbsp; There are two main forms of key encryption: Symmetric and Asymmetric Encryption. For our project, we will mainly explore Asymmetric Key Encryption. In this case, a public key will be used to create a one-way encryption of the transmitted data, which can only be decrypted by the recipients corresponding private key.

**Digital Certificates:**

&nbsp; PKI issues and manages digital certificates for authenticity and accountability between parties. These certificates are created by a Certificate Authority (CA) who is a trusted entity charged with verifying the identity of potential certificate recipients. CA also ensures the certificates are tamper-resistant, are traceable, includes expiration date, and adheres to other security protocols.

We will use a combination of the above components of PKI to create a Cloud Environment/Solution to help secure data in transit.


### 2. Relevant Services
**i. AWS Certificate Manager (ACM)**

&nbsp; ACM is a service we can use to manage and deploy public and private SSL/TLS certificates for our AWS services. Here, we can use public certificates that are provided by ACM

**ii. AWS Key Management Service (KMS)**

&nbsp; KMS can be used to create/control the public/private keys used to secure/encrypt data. AWS KMS supports Asymmetric key encryption, including RSA and ECC. These keys can be created in our AWS account

**iii. AWS CloudTrail**

&nbsp; AWS KMS can be integrated with Cloudtrail in order to keep track/log usage of our encrypted keys. This can ensure every interaction with our keys are recorded (useful for auditing/regulating key usage).

**iv. AWS Private Certificate Authority (PCA)**

&nbsp; PCA can be used to create/manage our own Private Certificates Authority hierarchies. Can be used to create Digital Certificates to send to ACM

The services above can (mostly) be integrated with each other. Using some/all of the above services to create a framework for our PKI should ensure a fairly robust cloud security solution.

***

## Milestone 2
### 1. Cloud Environment
Purpose: Allow employees to login into server via Certificate-Based Authentication using AWS services for our PKI. We wish to authenticate and isolate access by department\
Organization Parameters using 
- 5 Departments
- 50 Employees


[Link to Diagram](https://drive.google.com/file/d/18pXthr5pj5FqBYYh_NOa_NVQpQpbksGm/view?usp=sharing)\
![Milestone 2_ System Design drawio (1)](https://github.com/user-attachments/assets/b41ccaae-29bb-434d-8bf7-45963283e8b9)

### 2. System Deployment Plan
Using a task list or other descriptive methods, develop a plan of how you will deploy your systems that could include but not limited to:

Creation or use of AMI Templates\
Strategy for dealing with AWS SSH Keys (if needed)\
Networking configuration (if needed)\
Security Group configuration (if needed)

***
## Milestone 3
***
## Milestone 4
***



***
