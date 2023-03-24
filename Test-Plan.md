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

# 2. Features to be Tested
Each of the significant aspects that will be tested is listed below along with a brief description. A Test Design Specification will be added for each significant feature.

# 3.Test Design Specifications

### 3.1 Test for User Interface

#### 3.1.1 Register Page
Each user must have a username, email address, and phone number in order to register in the system. Then, it ought to generate a reliable password.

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
    <td>A valid credit card.</td>
    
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
    <td>Enter valid username, e-mail and password.</td>
    
  </tr>
</table>

</body>
</html>

#### 3.1.2 Login Page
To access the system, a user name and password are required. Then, a verification code to be delivered to the phone or e-mail must be typed into the system.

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
    <td>Enter valid and matched username, e-mail and password.</td>
    
  </tr>
</table>

</body>
</html>

#### 3.1.3 Forgot Password
It is decided on a password of at least 8 characters, one uppercase, one lowercase, at least one symbol, and at least one number.The forgotten password button must be pushed, the system's registered email address must be filled again, and the reset password button must be pressed. Then click the e-mail's provided link.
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
It is decided on a password of at least 8 characters, one uppercase, one lowercase, at least one symbol, and at least one number.A confirmation link must be clicked on the system-entered email address before the password may indeed be changed.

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

#### 3.1.5 Crypto Currency List




### 3.2 Test for Wallet Transactions 

#### 3.2.1 Account History

#### 3.2.2 Transaction Confirmation


