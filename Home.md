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

We plan to use a combination of the above components of PKI to create a Cloud Environment/Solution to help secure data in transit.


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
### 1. Cloud Environment Diagram
Purpose: Allow employees to login into server via Certificate-Based Authentication using AWS services for our PKI. We wish to authenticate and isolate access by department\
Organization Parameters using 
- 5 Departments
- 50 Employees


[Link to Diagram](https://drive.google.com/file/d/18pXthr5pj5FqBYYh_NOa_NVQpQpbksGm/view?usp=sharing)\
![Milestone 2_ System Design drawio (1)](https://github.com/user-attachments/assets/b41ccaae-29bb-434d-8bf7-45963283e8b9)

### 2. System Deployment Plan
i. Set up an AWS VPC for all of our servers/instances and connect VPC to an AWS Private Certificate Authority.  Only Administrators with access to central AWS servers should be able to access this service.

ii. CA Hierarchy: Administrators have access to root CA while department heads will be issuing CA

iii. Set up AWS Key Management Service to keep track/create asymmetrically encrypted key pairs.

iv. Integrate AWS CloudTrail to keep track of API calls/track user activity for AWS PCA. This can make sure all actions are logged and can be audited.

v. Use AWS S3 Cloud Storage to securely store certificates for backup as well as to store CloudTrail logs.

vi. Create EC2 Instance servers for the Login page and the respective department pages that it redirects to. Security group inbound rules only allow for TCP port 80 access to the Company’s IP/Subnet mask. Administrators (with keys on encrypted USB drives) can ssh into these instances to install Apache, create PHP scripts, write HTML, etc to configure website UI and backend. (Maybe use MySQL scripts to customize webpage to the signed-in user)

vii. Employees of each department will receive their own Digital certificate issued by their department heads (Issuing CA). They will have a private/public key pair to create digital signatures that — when used in conjunction with the certificate — can help servers authenticate their identity.


***
## Milestone 3

### 1. Deploy a functional Cloud environment for your example organization

First, we created a VPC to hold all of our AWS services/instances.
<img width="1014" alt="vpc_Creation" src="https://github.com/user-attachments/assets/961e3f1e-4d23-4d60-8a8e-460fbd9c6bd6">

We added subnets and changed the route table and internet gateway to allow for public internet access.
<img width="1090" alt="changing routes" src="https://github.com/user-attachments/assets/cf250ec7-704a-4cdf-bbe4-b3cec5a128b5">

Next, we set up our Certificate Authorities. It seems that ACM and Amazon Private Certificate Manager are not included as part of our AWS accounds, so we will be using OpenSSL for certificates.

Here, we first set up our Root (Administration) CA
![image5](https://github.com/user-attachments/assets/9042dca3-4c8d-4a4c-b77a-5cd66e6cde02)

Below is an example of our intermediate CA's getting created and authenticated by Root CA
![image2](https://github.com/user-attachments/assets/ad1c2d6f-1780-408a-8121-c647cd3ff07e)
![image1](https://github.com/user-attachments/assets/5ac4e0d3-e941-4560-8c1f-fe29cdec35ca)

We stored the public keys (the .pem files) into a Amazon S3 bucket under the file name truststore.pem:
![s3truststore](https://github.com/user-attachments/assets/c09e369a-2ec1-4876-9a22-d852754bfea9)

Employees will be able to create their own certificates that will be signed by the CA's via OpenSSL.

To create our Webpage, we created a Redhat instance within our new VPC, setting the security group to allow for SSH and HTTP traffic.
<img width="1045" alt="instanceforlogin" src="https://github.com/user-attachments/assets/bb68ccda-9ac6-4f46-a2f6-247f612c2db3">

After SSHing into this Redhat instance, we installed apache, and set up the framework of our website login UI + PHP mTLS authentication code. This includes a dropdown to select the department you are in and a place to input your employee certificate.
<img width="956" alt="simplefrontpage" src="https://github.com/user-attachments/assets/fd7356f9-8647-4763-88b5-3ad7d3b87ea1">

We would also have set up AWS Cloudtrail to further bolster our security solution; however, our AWS account does not have access to the service.

### 2. Test the Functionality of your Test Environment
Unfortunately we could not share VPC access to multiple "admins" due to AWS account restrictions. However we did test to make sure that our VPC access settings worked. As seen in the screenshots above, we were able to create a EC2 Redhat instance from our VPC and SSH into it. Screenshots in the section above also show successful connection to our instance via web browser. 



***
## Milestone 4
***



***
