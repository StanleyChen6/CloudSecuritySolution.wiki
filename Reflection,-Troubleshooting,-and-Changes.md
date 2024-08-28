where we had to make changes, learning experiences, etc...

![PKI](https://github.com/user-attachments/assets/9eafdcbc-4f64-4b81-9701-af4f5bfbdb4f)
![PKI For Certificate-Based Authentication v2 drawio](https://github.com/user-attachments/assets/f689912e-a58d-420a-a415-a8c48b34a447)

Due to restrictions on our AWS Academy Learner Lab account, we had to make some adjustments to the authentication process. To generate the Certificate Authority (CA) hierarchy and issue CAs for each department in our organization, we used OpenSSL instead of AWS Private Certificate Authority. We also used OpenSSL to generate client (employee) public/private key pairs. 

We were also unable to access AWS CloudTrail, which would've been a more comprehensive way to monitor certificate and key usage. As a workaround, we log of all login/access attempts along with submitted certificates, which can then be monitored for suspicious activity.