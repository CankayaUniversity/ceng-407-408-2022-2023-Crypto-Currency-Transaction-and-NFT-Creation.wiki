# 1. INTRODUCTION
***
## 1.1. Purpose of this document
The goal of this documentation is to go over the features and criteria of the "Crypto- currency, Transaction, and NFT creation" project in great detail. It will also include a sample UI to give you an idea of how the final product will look. In addition, the steps that will be taken during implementation will be thoroughly discussed. As a result, the reader of this SDD report will have a working knowledge of the project.
## 1.2. Scope of the project
The purpose of this document is to provide comprehensive information on the key components of cryptocurrency and wallet creation. This document contains the principles and features of cryptocurrency creation, wallet creation, and NFT design, as well as implementation functions and meanings. The definitions declared in the SRS document will be followed in this document.
## 1.3. Glossary
<!DOCTYPE html>
<html>
<head>

</head>
<body>

<table>
  <tr>
    <th>TERM</th>
    <th>DEFINITION</th>
  </tr>
  <tr>
    <td>Blockchain</td>
    <td>Blockchain is a method of recording information that makes it impossible or difficult for the system to be changed, hacked, or manipulated.</td>
   
  </tr>
   <tr>
    <td>Web 3.0</td>
    <td>The third generation of the internet focused on decentralization and semantic learning.</td>
    
  </tr>
  <tr>
    <td>Cyrpto-Currency</td>
    <td>A Cryptocurrency is just like a normal currency(a unit of storage and account and a means of exсhаnge) but in a digital platform and accepted universally.</td>
   
  </tr>
  <tr>
    <td>Cyrpto Wallet</td>
    <td>A cryptocurrency wallet is an account with software, hardware, and the owner's private key that may be used to purchase, sell, and (in most cases) sign transactions for the NFTs that were introduced to the world with the first cryptocurrency, Bitcoin.</td>
   
  </tr>
  <tr>
    <td>Hot Wallet</td>
    <td>Hot wallets are cryptocurrency wallets that are connected to the internet.</td>
   
  </tr>
  <tr>
    <td>Non-Fungible Tokens (NFT's)</td>
    <td>NFTs are digital assets and a unit of data stored on the blockchain that are not interchangeable because they are unique.</td>
    
  </tr>
 
</table>

</body>
</html>

# 2. SYSTEM OVERVIEW
***
We examined our functional requirements and the languages out there which support objectives of this project and information we want to learn.

As a result, in order to develop our Crypto-currency, we decided to use Solidify language and we want to release this crypt-currency on a Testnet of Ethereum (ex. Sepholia, Goerli, Rinkeby).

For our Crypto wallet we decided to design a web application which acts as a wallet and can connect to Ethereum Testnet of our choice. In order to develop this, we decided to use ASP.NET to developed our web server and application server, and as a database server, we decided to use MongoDB which is a NoSQL database service.
# 3. SYSTEM DESIGN
***
## 3.1. ARCHITECTURAL DESIGN
### **Web Server:** 
The web layer allows users to interact with the web wallet. We will use RazorPages provided by Visual Studio to design the Web layer.

### **Application Server:** 
Our application server is our second application layer. It will control our Web Server, connect to the Ethereum Blockchain to handle transactions and it will communicate with our Data Server. We will use Visual Studio's ASP.NET services to develop our Application Server.

### **Data Server:** 
Our third layer, the database layer stores data and sends these data to the application server when needed. We aim to use Mongo DB as a Database server.

![Architectual Design](https://github.com/R3TR05PH3R3/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/arch_design.png)
## 3.2 SYSTEM MODELLING
### 3.2.1 ACTIVITY DIAGRAMS
#### 3.2.1.1. REGISTER ACTIVITY DIAGRAM
![Register Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/SDD%20Drawings/register_activity_diagram.png)
#### 3.2.1.2. LOG IN & LOG OUT ACTIVITY DIAGRAMS
##### 3.2.1.2.1 LOG IN ACTIVITY DIAGRAM
![LOG IN ACTIVITY DIAGRAM](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/SDD%20Drawings/login_activitiy_diagram.jpg)
##### 3.2.1.2.1 LOG OUT ACTIVITY DIAGRAM
![LOG OUT ACTIVITY DIAGRAM](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/SDD%20Drawings/log%20out_activitiy_diagram.jpg)
#### 3.2.1.3. TRANSACTION ACTIVITY DIAGRAM
##### 3.2.1.3.1 BUYING ACTIVITY DIAGRAM
![Transaction buy activity diagram](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/SDD%20Drawings/transaction_buy_activity.png)
##### 3.2.1.3.2 SENDING ACTIVITY DIAGRAM
![Transaction buy activity diagram](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/SDD%20Drawings/transaction_send_activity.png)
### 3.2.2 SEQUENCE DIAGRAMS
#### 3.2.2.1. REGISTER SEQUENCE DIAGRAM
![Register sequence diagram](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/SDD%20Drawings/register%20sequence.png)
#### 3.2.2.2. LOG IN & LOG OUT SEQUENCE DIAGRAMS
##### 3.2.2.2.1 LOG IN SEQUENCE DIAGRAM
![Log in sequence diagram](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/SDD%20Drawings/login%20sequence.jpg)
##### 3.2.2.2.2 LOG OUT SEQUENCE DIAGRAM
![Log out sequence diagram](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/SDD%20Drawings/logout%20sequence.jpg)
#### 3.2.2.3. TRANSACTION SEQUENCE DIAGRAM
##### 3.2.2.3.1. SEND SEQUENCE DIAGRAM
![Send Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/send_seq.jpeg)
##### 3.2.2.3.2. BUY SEQUENCE DIAGRAM
![Buy Sequence Diagram](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/buy_seq.jpeg)
# 4.User Interface (UI) DESIGN
We designed sample User Interfaces for the key concepts of our web application. These UI pages are just to give an idea about how our web page operates within itself, as a result, these sample designs do not represent our final product.
## 4.1. Home Page
![Sample Home Page](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/UI%20DESIGN/Home_page.png)
## 4.2. Login Page
![Sample Login Page](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/UI%20DESIGN/login_page.png)
**Note: ** Our Register Page will also have a similar architecture compared to our login page.
## 4.3. Wallet Page
![Sample Wallet Page](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/UI%20DESIGN/Wallet_page.png)
# 5. References
[1]Nethereum. (n.d.). Nethereum. Retrieved January 3, 2023, from https://nethereum.com/

[2]Mongo DB Documentations. (n.d.). https://www.mongodb.com/docs/
