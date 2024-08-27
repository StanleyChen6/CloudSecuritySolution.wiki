# Cloud Environment Setup
1. First we will create Virtual private cloud (VPC) to contain instances/server our Project requires. This allows us to reduce exposure to potential attacks and unauthorized access through the custom configurations of network traffic rules/security groups. Creating our own VPC also allows us to limit access to servers within our VPC to specific IP addresses (i.e. We could limit access only to a company VPN). This provides lot of room for customization while also ensuring a secure location for our servers/instances.

<img width="1014" alt="vpc_Creation" src="https://github.com/user-attachments/assets/010636f3-8357-4771-a471-bc6e38d68028">

Make sure to change Routes in VPC from default to allow for correct network access

<img width="1090" alt="changing routes" src="https://github.com/user-attachments/assets/587b1f00-7336-4ee5-8fd2-473f040788cb">

We will also be setting up a EC2 Redhat instance under our new VPC. This will be the server that contains our Department Databases and other permission-required information.

<img width="1045" alt="instanceforlogin" src="https://github.com/user-attachments/assets/d97af7e1-4ea0-4af3-aeed-74c1d5cadbe8">

# Certificate Authority Setup
> So how do we get all the certificates that we need for authentication? As we do not have access to AWS Private Certificate Authority so we will be using OpenSSL to create our public/private keys as well as our digital certificates

1. First we set up a RootCA. This is the "head" of our hierarchy and will be responsible for validating our intermediate CA's. Only the uppermost members of administration (CEO, CFO, etc.) will have access to the RootCA's private key.

<img width="709" alt="RootCA" src="https://github.com/user-attachments/assets/be9ca71e-3f93-4b22-b691-0e5218480f7b">

2. Next we set up Intermediate CA's for each of our department heads (Our solution will have 4 departments). These will be used to create/sign Client Certificates for employees as well as our Server Certificates. We wish to minimize use of the RootCA to reduce the possibility of a security vulnerability. 

<img width="1176" alt="createIntCA" src="https://github.com/user-attachments/assets/3d607e5d-f6af-4dcf-bbf1-05453bd655be">

3. We will be storing each of these Root/IntermediateCA's into a AWS S3 bucket for safe storage and deleting them from the computers we generated them from. S3 buckets will be linked to our VPC. 

4. We will create a server certificate for our EC2 RedHat instance, signing it with an Intermediate CA for company servers.
IN PROGRESS

5. Employees of the company will create a CSR (certificate signing request) using their own private key that will be sent to their respective department heads. In return the department head will "sign" the .csr and provide them with their validated Client Certificate.

<img width="838" alt="clientcert" src="https://github.com/user-attachments/assets/6cb1189d-829d-49e9-85f0-1bb271b50406">

> There are two main forms of key encryption: Symmetric and Asymmetric Encryption. For our project, we will openSSL RSA encryption which is an asymmetric encryption method.

# Server Setup + Solution Implementation
1. SSH into our EC2 RedHat instance. To set up, we will be installing/updating Apache, openSSL, mySQL/MariaDB, PHP, and AWS CLI.




