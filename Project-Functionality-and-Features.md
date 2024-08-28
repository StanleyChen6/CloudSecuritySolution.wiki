# Understanding index.html:
## Code Block
~~~~
<!DOCTYPE html>

<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Registration Form</title>
    <link rel="stylesheet" href="styles.css" />
  </head>

<body>
    <h2>Login for Stanley and Andy's COSC55 Security Database</h2>
    // form that takes input and brings you to authenticate.php
    <form action="authenticate.php" method="post" enctype="multipart/form-data">
         <label for="clientCert">What department are you from?</label>
    // Dropdown to select which department you are from
         <select id="Departments" name="Departments">
                <option value="sales">Sales</option>
                <option value="engineering">Engineering</option>
                <option value="it">Information technology</option>
                <option value="hr">Human Resources</option>
                <option value="Root">Administration</option>
        </select> <br> <br>
        <label for="clientCert">Upload your Certificate:</label>
    // Way for User to input Client Certificate
        <input type="file" id="clientCert" name="clientCert" required> <br> <br>
        <button type="submit">Submit</button>
        <br>
	<div style="display: flex; justify-content: center; align-items: center;">
                <img src="gigachad.png" alt="Example Image">
            </div>
    </form>
</body>
</html>
~~~~

1. index.html is the default browser page that our RedHat EC2 instance sends users to (we use an Apache server). For us, this file serves as the "sign-in" page. The html code creates a dropdown that allows users to select which department database they would like to view and a file input portion to that will allow employees to input their client certificates.


# Understanding authenticate.php:
## Code Block
~~~~
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Registration Form</title>
    <link rel="stylesheet" href="styles.css" />
    <body style='text-align: center;'>
    
    <style> 
	table, th, td {
                border: 1px solid white;
                border-collapse: collapse;
        }

	th, td {
                padding: 15px; 
        }

	table.center {
                margin-left: auto; 
                margin-right: auto;
        }
        
       	caption {
                text-align:left;
                font-size: 20px;
                margin-bottom: 20px;
        }
    </style>

    <div style="display: flex; justify-content: center; align-items: center;"></div>
  </head>
<body>


<?php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
        if (isset($_FILES['clientCert']) && $_FILES['clientCert']['error'] == UPLOAD_ERR_OK) {
                $fileTmpPath = $_FILES['clientCert']['tmp_name'];
                $fileName = $_FILES['clientCert']['name'];
                $fileNameCmps = explode(".", $fileName);
                $fileExtension = strtolower(end($fileNameCmps));

                $allowedExts = array('key', 'pem');

                $department = filter_input(INPUT_POST, 'Departments', FILTER_SANITIZE_STRING);
                if (in_array($fileExtension, $allowedExts)) {
                        $fileContent = file_get_contents($fileTmpPath);
                        $rootContent = file_get_contents("/var/www/html/". $department . "CA.pem");     
                        $parsed = openssl_x509_parse($fileContent);
                        $valid = openssl_x509_verify($fileContent,$rootContent);
                        
                       	if (isset($parsed['subject']['CN'])) {
                                $displayName = strtoupper( $parsed["subject"]["CN"]);   
                        }
                        else{
                             	$displayName = '';
                        }

                        if ($valid == 1){
                                $username="employee";
                                $password="employee123";
                                $database=$department;
                                $mysqli=new mysqli("localhost", $username, $password, $database);

                                if ($mysqli->connect_error) {
                                        die("Connection failed: " . $mysqli->connect_error);
                                }
                                $displayDepartment = strtoupper($database);
                                echo "<h1>Welcome $displayName to the $displayDepartment Department Database.</h1> <br><br>";

                                $getTables = "SHOW TABLES";
                                $tblResult = $mysqli->query($getTables);
                                $tables = array();


                                while ($tblRow = mysqli_fetch_row($tblResult)) {
                                        array_push($tables, $tblRow[0]);
                                }

                                foreach ($tables as $tblName){

                                        $query = "SELECT * FROM `$tblName`";

                                        $result = $mysqli->query($query);
                                        $info = array();
                                        while ($row = $result->fetch_assoc()) {
                                                $info[] = $row; 
                                        }

                                        $col = array_keys(reset($info));
                                        echo "<table class = 'center'>";
                                        echo "<caption>Table Name: $tblName </captiion>";
                                        echo "<tr>";
                                        foreach ($col as $header) {
                                                echo "<th>" . $header . "</th>";
                                        }
                                        echo "</tr>";

                                        foreach ($info as $row) {
                                                echo "<tr>";
                                                foreach ($col as $header) {
                                                        echo "<td>" . $row[$header] . "</td>";
                                                }
                                                echo "</tr>";
                                        }
                                }
                                echo "</table>";
                                

                        }
                        else { 
                                echo "Invalid Certificate.";
                                echo '<p>Please select correct department/certificate and try again.</p>';
                                echo '<form action="index.html" method="get">';
                                echo '<button type="submit">Try Again</button>';
                                echo '</form>';
                        }
                } 
                else {
                      	echo "Invalid file extension. Allowed extensions are: " . implode(", ", $allowedExts);
                        echo '<Please try again.</p>';
                        echo '<form action="index.html" method="get">';
                        echo '<button type="submit">Try Again</button>';
                        echo '</form>';
                }
        } 
        else {
                echo "No file uploaded or there was an upload error.";
                echo '<p>Please try again.</p>';
                echo '<form action="index.html" method="get">';
                echo '<button type="submit">Try Again</button>';
                echo '</form>';
        }
} 
else {
      	echo "Invalid request.";
        echo '<p>Something went wrong. Please try again.</p>';
        echo '<form action="index.html" method="get">';
        echo '<button type="submit">Try Again</button>';
        echo '</form>';
}
?>

</body>
</html>
~~~~

## Certificate Authentication

Our .php file has a few error handlers in order to prevent unauthorized access to department databases. These include:
1. The inputted information must not be empty. This also makes sure that the user cannot just type in ip-address.com/authenticate.php to access .php file.
2. We limit the possible extension types that a inputted client certificate can have to .key and .pem.
3. Perhaps most importantly, we validate the user's client certificate with the intermediateCA.pem file of the department they selected in the dropdown menu of index.html. We do this through the following code snippet: 

~~~~
$fileTmpPath = $_FILES['clientCert']['tmp_name'];
                $fileName = $_FILES['clientCert']['name'];
                $fileNameCmps = explode(".", $fileName);
                $fileExtension = strtolower(end($fileNameCmps));
                $allowedExts = array('key', 'pem');
                $department = filter_input(INPUT_POST, 'Departments', FILTER_SANITIZE_STRING);
                if (in_array($fileExtension, $allowedExts)) {
                        $fileContent = file_get_contents($fileTmpPath);
                        $rootContent = file_get_contents("/var/www/html/". $department . "CA.pem");     
                        $parsed = openssl_x509_parse($fileContent); // parse certificate for info
                        $valid = openssl_x509_verify($fileContent,$rootContent); // verify signed by Intermediate CA
~~~~
PHP has some built in openssl commands. For example openssl_x509_parse() takes in a certificate and returns certificate information (Like Org. Name) in an array. We will use openssl_x509_verify(); to validate the inputted client certificate with the key of the CA it was signed by. This function will return 1 if authentication succeeds. Which intermediate CA we use will be determined based on the department the user selects through the dropdown. 

However openssl_x509_verify() requires strings to be passed in as parameters, so we first have to get the contents of the inputted client certificate as well as the intermediateCA.pem file (was stored in S3 bucket).

If the certificate is valid we will output the respective database (using mysql) for the employee’s department, else we return errors. We can also use openssl_x509_parse() to customize the outputted result as we can search the parsed array for our Employee's common name, which in our case we made it their first name.

> PHP Documentation found on https://www.php.net/manual/en/function.openssl-x509-verify.php


## Database Parsing/Output
If Certificate Authentication succeeds, we will connect to the mySQL database of the department the user is accessing:
~~~~
$username="employee";
                                $password="employee123";
                                $database=$department;
                                $mysqli=new mysqli("localhost", $username, $password, $database);
~~~~

In order to "automate" the process for outputting the database as HTML, we wrote code to parse through each table name of the database

~~~~
$getTables = "SHOW TABLES";
                                $tblResult = $mysqli->query($getTables);
                                $tables = array();


                                while ($tblRow = mysqli_fetch_row($tblResult)) {
                                        array_push($tables, $tblRow[0]);
                                }
~~~~ 

And for each tablename in our $tables array, we will run a SELECT * FROM tablename query to output the information of each table. This means that if an administrator were to go into the root MariaDB database to add/insert more tables or information, our PHP output would be automatically updated with the new information.

# Test Cases/Inputs

### 1. Valid Certificates
Access to database will only be authenticated if you have correctly signed client certificate file and correctly selected department you are from. Here is an example of an engineering employee successfully entering engineering database. Note the customized "Welcome" message that retrieves employee name from their certificate information:
<img width="1154" alt="engineerexampleinput" src="https://github.com/user-attachments/assets/de33bdc0-efa8-4554-8489-aab1407085ac">
<img width="1155" alt="engineerexample output" src="https://github.com/user-attachments/assets/a0638879-0ca9-4877-a7be-ee1ac753ef9c">

Here are more valid examples:

Sales Employee:
 
<img width="803" alt="Screenshot 2024-08-27 at 8 46 09 PM" src="https://github.com/user-attachments/assets/ac53b9d9-d69a-412b-91b3-4b25109a4ac7">
<img width="1094" alt="Screenshot 2024-08-27 at 8 46 20 PM" src="https://github.com/user-attachments/assets/da91864f-974d-495d-9e8d-140fc72f2ba0">

IT Employee:

<img width="1498" alt="Screenshot 2024-08-27 at 9 50 34 PM" src="https://github.com/user-attachments/assets/4ec4e01b-e510-4a3b-bd26-a8320058b6bb">

### 2. Invalid Certificate/ Department
However, if for example we were sales employee, and wished to enter the IT department. We would be rejected. The same logic follows for any users who use an invalid certificate. Error screen will tell user the certificate is invalid and give button to return them to index.html:
<img width="932" alt="invalidcertinput" src="https://github.com/user-attachments/assets/ebb97990-5d54-453f-bfb8-e3becfdcae36">
<img width="959" alt="invalidcertoutput" src="https://github.com/user-attachments/assets/a3340717-b493-4c3e-be01-40ea5a2d5343">

### 3. Invalid file extention
Certificates with extension that are not .key or .pem will also be rejected:
<img width="938" alt="invalidextentioninput" src="https://github.com/user-attachments/assets/6dc5067e-e6a0-4ffc-bb4a-10b60b28e1a0">
<img width="781" alt="invalidextoutput" src="https://github.com/user-attachments/assets/27f35ab1-8c53-4076-98f7-2254d6afee7f">

### 4. No input
Of course, if you try to access ip-address/authenticate.php without first submitting input.html, you will also be rejected:
<img width="769" alt="access without input" src="https://github.com/user-attachments/assets/fc712aa9-578f-4af6-b43d-1ca093b88387">

Each error type has their own error screen which allows users to figure out what they did wrong if it was an accident. If we installed a API tracker for our web server that tracks when/how often each error type occurs, we could also use this information to identify potential vulnerabilities/avenues for attack within the system.

