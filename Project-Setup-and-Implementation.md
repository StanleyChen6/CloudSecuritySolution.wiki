> Analysis/Further Details on index.html and authenticate.php code can be found under [Project Functionality and Features Wiki Page](https://github.com/StanleyChen6/CloudSecuritySolution/wiki/Project-Functionality-and-Features)

# Cloud Environment Setup
1. First we will create a virtual private cloud (VPC) to contain instances/server our Project requires. This allows us to reduce exposure to potential attacks and unauthorized access through the custom configurations of network traffic rules/security groups. Creating our own VPC also allows us to limit access to servers within our VPC to specific IP addresses (i.e. We could limit access only to a company VPN). This provides lot of room for customization while also ensuring a secure location for our servers/instances.

<img width="1014" alt="vpc_Creation" src="https://github.com/user-attachments/assets/010636f3-8357-4771-a471-bc6e38d68028">

Make sure to change Routes in VPC from default to allow for correct network access

<img width="1090" alt="changing routes" src="https://github.com/user-attachments/assets/587b1f00-7336-4ee5-8fd2-473f040788cb">

We will also be setting up a EC2 Redhat instance under our new VPC. This will be the server that contains our Department Databases and other permission-required information.

<img width="1045" alt="instanceforlogin" src="https://github.com/user-attachments/assets/d97af7e1-4ea0-4af3-aeed-74c1d5cadbe8">

# CA Hierarchy/Certificates Setup
> So how do we get all the certificates that we need for authentication? As we do not have access to AWS Private Certificate Authority, we will be using OpenSSL to create our public/private keys as well as our digital certificates

1. First we set up a RootCA. This is the "head" of our hierarchy and will be responsible for validating our intermediate CA's. Only the uppermost members of administration (CEO, CFO, etc.) will have access to the RootCA's private key.

<img width="709" alt="RootCA" src="https://github.com/user-attachments/assets/be9ca71e-3f93-4b22-b691-0e5218480f7b">

2. Next we set up Intermediate CA's for each of our department heads (Our solution will have 4 departments). These will be used to create/sign Client Certificates for employees as well as our Server Certificates. We minimize use of the Root CA to reduce the possibility of a security vulnerability. 

<img width="1176" alt="createIntCA" src="https://github.com/user-attachments/assets/3d607e5d-f6af-4dcf-bbf1-05453bd655be">

3. We will be storing each of these Root/IntermediateCA's into a AWS S3 bucket for safe storage and deleting them from the computers we generated them from. S3 buckets will be linked to our VPC. 
<img width="1083" alt="Screenshot 2024-08-27 at 8 54 14 PM" src="https://github.com/user-attachments/assets/ef268994-7740-412c-b3fa-7c597fb1c8c4">

4. We will create a server certificate for our EC2 RedHat instance, signing it with our RootCA for company servers. We also go into the config files to improve certificate security

<img width="602" alt="Screenshot 2024-08-27 at 10 29 24 PM" src="https://github.com/user-attachments/assets/32b2e761-c6b8-49b4-951a-33f237573182">

Qualys Report shows us that one reason our server's certificate is not trusted is due to our long date of expiration. Those that follow this setup should take note to reduce the time frame CA is valid for:

<img width="1076" alt="Screenshot 2024-08-27 at 10 28 05 PM" src="https://github.com/user-attachments/assets/bf1ccc7e-add2-4de3-ac82-f33882e3bd48">

We could make a app or browser extension for all our employees that would authenticate the server certificate from the client end. Doing this would allow us to make a more robust certificate-authentication system, one similar to mtls.

5. Employees of the company will create a CSR (certificate signing request) using their own private key that will be sent to their respective department heads. In return the department head will "sign" the .csr and provide them with their validated Client Certificate.

<img width="838" alt="clientcert" src="https://github.com/user-attachments/assets/6cb1189d-829d-49e9-85f0-1bb271b50406">

> There are two main forms of key encryption: Symmetric and Asymmetric Encryption. For our project, we will openSSL RSA encryption which is an asymmetric encryption method.

# Server Setup
1. SSH into our EC2 RedHat instance. To set up, we will be installing/updating Apache, openSSL, mySQL/MariaDB, PHP, and AWS CLI.

<img width="567" alt="AWS CLI" src="https://github.com/user-attachments/assets/7ed7bd12-2cd7-4960-987f-ca0d1a9d659e">

<img width="593" alt="mySQL" src="https://github.com/user-attachments/assets/5ec8e51a-914f-48ad-99b4-15f70e0d6206">

2. Use AWS CLI to import our Certificate Authority .pem files into our server from S3 bucket.

3. Create databases using MySQL for each department. These will be the "protected" information stored in our browser. Make sure to create a local user account with "Read-only" permissions, this will be used by PHP script to access these databases. 

<img width="307" alt="databases" src="https://github.com/user-attachments/assets/11ab3d0a-6144-4373-b2d2-7d7686d6e9ba">
<img width="596" alt="createdatabase" src="https://github.com/user-attachments/assets/5909283c-009b-4b72-a943-730b14946e11">
<img width="615" alt="Screenshot 2024-08-27 at 8 35 28 PM" src="https://github.com/user-attachments/assets/e1a6c50f-c1fa-4cf8-b4ad-900e7e9efe57">


4. cd into /var/www/html directory and create index.html file that has basic UI for user login using certificates. This will include a dropdown to select department of employee and a place for employee to input their client certificate as a file. Code and further comments for index.html will be under the [Project Functionality and Features Wiki Page](https://github.com/StanleyChen6/CloudSecuritySolution/wiki/Project-Functionality-and-Features)


<img width="1155" alt="Screenshot 2024-08-27 at 3 44 30 PM" src="https://github.com/user-attachments/assets/f75a4b7a-99e3-4128-be65-b1ae425c4095">

5. We will also create a authenticate.php file that will validate these client certificates and take authenticated users to their respective database webpage. Code and further comments for authenticate.php will be under the [Project Functionality and Features Wiki Page](https://github.com/StanleyChen6/CloudSecuritySolution/wiki/Project-Functionality-and-Features)



