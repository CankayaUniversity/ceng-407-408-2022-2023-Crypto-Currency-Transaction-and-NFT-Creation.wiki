# 1.Introduction
### 1.1 Version Control
<!DOCTYPE html>
<html>
<head>
</head>
<body>
<table>
  <tr>
    <th>Version Number</th>
    <th>Description of Changes</th>
    <th>Date</th>
  </tr>
  <tr>
    <td>1.0</td>
    <td>First Version</td>
    <td>March 2023</td>
  </tr>
</table>
</body>
</html>

### 1.2 Overview
The usage status of Crypto-currency wallet users specified in the SRS document will be tested.

### 1.3 Scope
This document encapsulates the test plan of the use cases, test design specifications and the test cases correspond to test plan.

# 2. Features to Be Tested
Each of the significant aspects that will be tested is listed below along with a brief description. A Test Design Specification will be added for each significant feature.

# 3.Test Design Specifications

### 3.1 Test for User Interface

#### 3.1.1 Register Page
Each user must have a name-surname and e-mail address in order to register in the system. Then, it ought to generate a reliable password.

<!DOCTYPE html>
<html>
<head>
</head>
<body>

<table>
  <tr>
    <th>ID</th>
    <th>3.1.1</th>
   
  <tr>
    <td>Purpose</td>
    <td>Register into the system.</td>
    
  </tr>
  <tr>
    <td>Requirements</td>
    <td>A valid e-mail address.</td>
    
  </tr>
  <tr>
    <td>Priority</td>
    <td>Medium</td>
    
  </tr>
  <tr>
    <td>Estimated Time Needed</td>
    <td>5 min</td>
    
  </tr>
  <tr>
    <td>Dependencey</td>
    <td>A valid user account.</td>
    
  </tr>
  <tr>
    <td>Procedure</td>
    <td>Enter valid name-surname, e-mail and password.</td>
    
  </tr>
</table>

</body>
</html>

#### 3.1.2 Login Page
To access the system, an e-mail address and password are required. 

<!DOCTYPE html>
<html>
<head>

</head>
<body>

<table>
  <tr>
    <th>ID</th>
    <th>3.1.2</th>
   
  <tr>
    <td>Purpose</td>
    <td>Login to the system.</td>
    
  </tr>
  <tr>
    <td>Requirements</td>
    <td>-</td>
    
  </tr>
  <tr>
    <td>Priority</td>
    <td>Medium</td>
    
  </tr>
  <tr>
    <td>Estimated Time Needed</td>
    <td>1 min</td>
    
  </tr>
  <tr>
    <td>Dependencey</td>
    <td>User account must exist.</td>
    
  </tr>
  <tr>
    <td>Procedure</td>
    <td>Enter valid and matched e-mail and password.</td>
    
  </tr>
</table>

</body>
</html>

#### 3.1.3 Forgot Password
It is decided on a password of at least 8 characters, one uppercase, one lowercase, at least one symbol, and at least one number.The forgotten password button must be pushed, the system's registered e-mail address must be filled again, and the reset password button must be pressed. Then click the e-mail's provided link.
<!DOCTYPE html>
<html>
<head>

</head>
<body>

<table>
  <tr>
    <th>ID</th>
    <th>3.1.3</th>
   
  <tr>
    <td>Purpose</td>
    <td>Reset password.</td>
    
  </tr>
  <tr>
    <td>Requirements</td>
    <td>-</td>
    
  </tr>
  <tr>
    <td>Priority</td>
    <td>Low</td>
    
  </tr>
  <tr>
    <td>Estimated Time Needed</td>
    <td>3 min</td>
    
  </tr>
  <tr>
    <td>Dependencey</td>
    <td>E-mail entered by user must exist and valid.</td>
    
  </tr>
  <tr>
    <td>Procedure</td>
    <td>User will fill e-mail part and click reset password button.</td>
    
  </tr>
</table>

</body>
</html>


#### 3.1.4 Change Password
It is decided on a password of at least 8 characters, one uppercase, one lowercase, at least one symbol, and at least one number.A confirmation link must be clicked on the system-entered e-mail address before the password may indeed be changed.

<!DOCTYPE html>
<html>
<head>

</head>
<body>

<table>
  <tr>
    <th>ID</th>
    <th>3.1.4</th>
   
  <tr>
    <td>Purpose</td>
    <td>Change password.</td>
    
  </tr>
  <tr>
    <td>Requirements</td>
    <td>-</td>
    
  </tr>
  <tr>
    <td>Priority</td>
    <td>Low</td>
    
  </tr>
  <tr>
    <td>Estimated Time Needed</td>
    <td>3 min</td>
    
  </tr>
  <tr>
    <td>Dependencey</td>
    <td>Login to the system and press profile page.Then choose password sub page and fill current password.</td>
    
  </tr>
  <tr>
    <td>Procedure</td>
    <td>User will fill current password part and create a new password.Then user must confirm new password and click update password button.</td>
    
  </tr>
</table>

</body>
</html>



### 3.2 Test for Wallet Transactions 

#### 3.2.1 Transaction
An valid MetaMask wallet address and enough gas price (test networks get different prices and test tokens) to token transfer are required to have to be successful.

<!DOCTYPE html>
<html>
<head>

</head>
<body>

<table>
  <tr>
    <th>ID</th>
    <th>3.2.1</th>
   
  <tr>
    <td>Purpose</td>
    <td>Token Transaction .</td>
    
  </tr>
  <tr>
    <td>Requirements</td>
    <td> An wallet address transfer to.</td>
    
  </tr>
  <tr>
    <td>Priority</td>
    <td>High</td>
    
  </tr>
  <tr>
    <td>Estimated Time Needed</td>
    <td>3-5 min</td>
    
  </tr>
  <tr>
    <td>Dependencey</td>
    <td>Login to the system and connect to MetaMask wallet account.</td>
    
  </tr>
  <tr>
    <td>Procedure</td>
    <td>User connects to a valid MetaMask wallet account.Then user must provide another wallet address for transfer and amount of token.</td>
    
  </tr>
</table>

</body>
</html>

#### 3.2.2 Transaction History 

All transfers made are recorded as day, hour, token value and sender-receiver account.

<!DOCTYPE html>
<html>
<head>

</head>
<body>

<table>
  <tr>
    <th>ID</th>
    <th>3.2.2</th>
   
  <tr>
    <td>Purpose</td>
    <td>To view latest transactions.</td>
    
  </tr>
  <tr>
    <td>Requirements</td>
    <td>-</td>
    
  </tr>
  <tr>
    <td>Priority</td>
    <td>Medium</td>
    
  </tr>
  <tr>
    <td>Estimated Time Needed</td>
    <td>1 min</td>
    
  </tr>
  <tr>
    <td>Dependencey</td>
    <td>Login to the system.</td>
    
  </tr>
  <tr>
    <td>Procedure</td>
    <td>User slides transaction pages and reaches latest transactions.</td>
    
  </tr>
</table>

</body>
</html>


