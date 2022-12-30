# 1. INTRODUCTION
***
## 1.1.Purpose
This document contains information about creating a new Crypto-currency, A Crypto wallet web application, and NFTs. This project includes information about the fundamentals of how blockchains and cryptocurrencies work and how these new technologies are developed. This document provides detailed information about the requirements of the project. It reflects the identified constraints and proposed software functionalities. Moreover, the SRS document explains how participants interact with the crypto wallet.
## 1.2.Scope of Project
Crypto-currency is just like a regular currency(a unit of storage, account, and a means of exchange) but in a digital platform and accepted universally. Cryptocurrencies do not have a central issuing or regulating authority, instead using a decentralized system(Web 3.0) to record transactions and issue new units. Cryptocurrencies run on a distributed public ledger called blockchain, a record of all transactions updated and held by currency holders.

A Crypto-currency wallet is where you keep your private keys. It could be a dedicated device (hardware wallet), an app on your computer or smartphone, or even a piece of paper. Most users will rely on wallets to interact with a cryptocurrency network. Different types will provide varying levels of functionality, and a paper wallet cannot sign transactions or display current currency prices.

NFTs are tokens that we can use to represent ownership of unique items. NFT stands for non-fungible token. Non-fungible is an economic term that you could use to describe things. These things are not interchangeable with other items because they have unique properties.
## 1.3.Glossary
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

## 1.4.Overview of the Document

# 2. OVERALL DESCRIPTION
***
## 2.1.Product Perspective
A digital currency that enables people to transfer value via the internet. The 3 major aspects of this project will proceed crypto-currency, crypto wallets, and NFT's.The basic idea behind crypto-currencies is to create a secure financial system that allows for decentralized transactions (blockchain). Crypto-currency wallets offer a simple interface for managing users' crypto balances and storing public and private keys.They also support blockchain-based cryptocurrency transfers. An immutable token (NFT) is a type of blockchain cryptographic token that represents a unique asset.Because NFT's are not interchangeable, they can be used as digital proof of authenticity and ownership.The goal of this project is to grow it by focusing on blockchain, crypto-currency, a crypto wallet, and NFT in general.
### 2.1.1.Development Methodology
We have intended to develop the project using agile methodology, which is an iterative development-based software development methodology.Agile methodology promotes continuous development and testing iteration throughout the software development process.Agile is a term used to describe development methodologies that involve group members participation, learning, and improvement.This method enables the group to cooperate quickly and efficiently. This increased focus is beneficial in minimizing the overall risks associated with software development.Given these steps, the agile method is the best fit for the project we are working on.

#### Agile Methodology Principles: 
* User satisfaction requires continuous software development.
* Changing requirements must be implemented in order for the created product to maintain its competitive advantage.
* Developers must collaborate throughout the project, and face-to-face communication is the most effective way to transfer knowledge.
* The best product is generally produced by a group with enhanced organizational and communication skills.
## 2.2.User Characteristic
### 2.2.1.Users
* Users must be over the age of 18.
* To use this website, users must have access to a computer(with camera), the internet, and a browser.
* Users must first register with a valid email address and personal phone number in order to access the website. 
* During registration, a valid password should also be created.
* A message and e-mail verification code must be entered into the system during the registration process and subsequent logins.
* During the registration process, the system requests a front and back ID or driver's license photo in jpeg, png or pdf format.
* Users must scan their faces from the computer camera in a bright atmosphere after uploading their login details.
* Users must have a bank account in their own name, and the iban provided by the system can only transact with the iban of the user's bank account on their behalf.
* Users must know English.
### 2.2.2.Admin 

Crypto wallets cannot have admins and crypto-currencies and NFT's cannot own any admins because they are not a website or a system.

# 3. REQUIREMENTS SPECIFICATION
*** 
## 3.1.External Interface Requirements

### 3.1.1.User interfaces
The user interface of the system (Crypto-Currency-Transaction and NFT Creation) is simple and easy to understand. The user interface will be any web browser for the crypto wallet. Additionally, our website is compatible with tablets and mobile phones running Android and iOS.For access to the system, a registration process will be required. Users must be at least 18 years old to sign up. Users also need to have access to the internet, a computer with a camera, a valid personal phone number, and an active e-mail address.Users can sign up for the system by establishing a strong password using information such as their names, last names, genders, phone numbers, and e-mail addresses. Users must enter their IBAN addresses into the system after logging in, assuming they are correct and in their own names.According on user preference, a security code is delivered to users' e-mail addresses or phones each time they enter into the system. Users can use the security code in addition to their passwords to access the system.

### 3.1.2.Hardware interfaces
As a web system, this system can be used on computer's, mobile devices, and tablets. Our technology offers support for online video and audio. The hardware supports for these is present on the system.

### 3.1.3.Software interfaces

Since the system will operate online, it supports all web browsers. For storing user data, SQL database management systems are used.SQL, a database management technology, allows for rapid data management. Blockchain is an open source computer program that is used to ensure system security.Crypto wallet, crypto money, and NFT were all constructed using the.NET framework and Microsoft SQL Server. 

### 3.1.4.Communications interfaces

Because the many components of the system are dispersed, communication between them is crucial. However, the underlying web operating systems handle the system, therefore it doesn't matter how the connection is given. As a system communication interface, cameras are used.


## 3.2.Functional Requirements 
### 3.2.1.Profile Management Use Case
![Use case diagram for Profile Management](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/usecase%203.2.1.png)
* Users are only limited to open one account.
* Users have the ability to log in and out of the system.
* When users log in to the system, a confirmation code is received via message and e-mail.
* The last login information, the user ID assigned to the user, and the user's current assets are presented when the system is accessed.
### 3.2.2.Options Menu Use Case for Setting 
![Use case diagram for Options Menu for Setting](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/Usecase%203.2.2.jpg)
* Users can set options such as currency and time zone from the options section.
* If a user wishes to change their password, confirmation via e-mail is required. The link in the e-mail is used to reset the password.
* For account security, when users log in from different devices, an e-mail notification is sent to the account owner. The devices section of the user account contains information such as location, device, time, and date.
* Users are given the right to delete their account.

### 3.2.3. Sending/Buying Transaction Use Case Settings
![Use case diagram for Transaction for Setting](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/3.2.3.jpg)
* User can receive and send currencies(50 million $ per a day) from/to other crypto wallets.
* To send currencies to another wallet, user must own the public key of the other wallet.
* User can choose the transaction amount(max limit is 50 million $).
* User can view transaction information one more time before accepting it if they want to.
* External wallets can be either external crypto-currency wallets, external online money wallets or Testnet Faucets.

## 3.3.Performance Requirement 
## 3.4.Software System attributes 
### 3.4.1.Portability
* Our crypto-currency and NFTs will be accessible from any existing Ethereum wallets and Ethereum Blockchain, so no external portability requirements are required.
* Our Crypto wallet, on the other hand, will be accessible through Internet browsers such as Google Chrome, Safari, and Firefox.
### 3.4.2.Performance
* When user wants to accesses his/her private key(s), the system must inform user about how to protect their private key(s) and why private key is important.
* The system must show the user only the crypto wallet that they chose, if they have more than one wallets in their account, these wallets should not be visible unless they want to view them.
* If our user purchases more than one crypto-currency from the same blockchain, the system must also show their balance from their wallets specified to the blockchain at hand.
* User can withdraw a limited amount(50 million $ per a day) of currency. 
### 3.4.3.Usability
* System sends user verification code before any purchases of crypto-currencies.
* System lets user to choose their notification method(s) for different notifications before creating an account or from options menu.
### 3.4.4.Adaptability 
### 3.4.5.Scalability 

## 3.5.Safety Requirement 
The system must protect user data, and keys, both public and private (blockchain).
## 3.6 Data Flow Diagrams
### 3.6.1 Context Diagram
![Context Diagram for the Crypto wallet](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Crypto-Currency-Transaction-and-NFT-Creation/blob/main/contextu%20diagramchan.png)
# 4. REFERENCES
https://en.wikipedia.org/wiki/Solidity

https://www.guru99.com/agile-scrum-extreme-testing.html

https://lucidspark.com/blog/what-is-agile-methodology
*** 