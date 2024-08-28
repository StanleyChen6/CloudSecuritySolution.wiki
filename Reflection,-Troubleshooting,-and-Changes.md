# Changes to our Cloud Security Environment (Before and After Diagrams):
<img src="https://github.com/user-attachments/assets/9eafdcbc-4f64-4b81-9701-af4f5bfbdb4f" width="47%" />
<img src="https://github.com/user-attachments/assets/8653ecdc-087f-45ee-bf80-48459a2046fb" width="47%" />

Due to restrictions on our AWS Academy Learner Lab account, we had to make some adjustments to PKI implementation framework. To generate the Certificate Authority (CA) hierarchy and issue CAs for each department in our organization, we used OpenSSL instead of AWS Private Certificate Authority. We also used OpenSSL to generate client (employee) public/private key pairs instead of AWS KMS. 

Similarly, we were unable to access AWS CloudTrail, which would've been a more comprehensive way to monitor certificate and key usage. As a workaround, an API could be used to monitor login/access attempts along with submitted certificates, which can then be screened for suspicious activity.

# Troubleshooting/Journal:
1. Not having had much prior experience with html/PHP, writing the index.html and authenticate.php code involved a lot of trial and error. We started with a simple front page that accepted user input files, but had no way to actually read these files using PHP. However, after experimenting with the code, we realized that we could store the file in a temporary path and use file_get_contents($fileTmpPath) to read the contents of the file as string. 

Front page:

<img width="956" alt="simplefrontpage" src="https://github.com/user-attachments/assets/e2a9c2b3-5a8e-4914-ac5a-da72b4dd7ec4">

Here is an output of how the PHP file would read our inputted file:

<img width="838" alt="Screenshot 2024-08-26 at 10 59 39 PM" src="https://github.com/user-attachments/assets/6fea5b66-6518-4d22-9fd0-008832285066">

2. We heavily relied on https://www.php.net/manual/en/ for their PHP documentation. We experimented with openssl_x509_parse() function by echoing out var_dump(openssl_x509_parse($certificate)). Through this we realized that the function returns an array containing certificate information. We were able to use this to create a custom "welcome" message after a employee successfully authenticates with our server. Output of parse: 

![74641915965__82CBC3CA-6C06-4904-94AC-C3576E2DDE6F](https://github.com/user-attachments/assets/0fade521-a6ea-4628-9f45-551a1a7b565b)

3. After experimenting with multiple different certificate authentication services/methods, we found that PHP has a built in openssl_x509_verify() function that takes in 2 parameters. This is used to "verify that the  certificate was signed by the private key corresponding to public key" (direct quote from php.net manual). As seen in the image below, we were eventually able to successfully return a 1, signifying we had a valid client certificate:

![74641915965__82CBC3CA-6C06-4904-94AC-C3576E2DDE6F](https://github.com/user-attachments/assets/0f9d3e3a-e4a4-41fd-8c31-7ef0c0a9498a)

4. When creating our databases, we realized that granting all privileges to our PHP user might be a security concern. Therefore we went back in and only granted permissions for SELECT. This way, no sql attacks will be able to add/delete from our databases. In addition, employees of one department will only have permission to view their respective databases, ensuring that no one is able to access unauthorized information.

5. When trying to output the respective department database in our authenticate.php file, we struggled with iterating through the various tables and information within the tables. In the end we ended up converting these pieces of information into an array and iterated through them. Screenshot of initial stage of tables working

![databasearray](https://github.com/user-attachments/assets/2bfddfe8-a828-46cb-a123-4616430007b3)




