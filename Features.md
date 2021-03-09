### Digital Trust Features

| Feature List |
| ------------ |
| [Verifiable Credential](Features#verifiable-credentials-vc) |  
| [Register with network](Features#register-with-a-network) |  
| [Manage Business Partner Wallet](Features#manage-business-partner-wallet) |  
| [Enter B2B Agreement](Features#Enter-B2B-Agreement) |  
| [Credential Request from Issuer](Features#Credential-Request-from-Issuer) |  
| [Issue or Receive Credentials from Connection](Features#Issue-or-Receive-Credentials-from-Connection) |  
| [Request information from a Connection](Features#Request-information-from-a-Connection) |  
| [Register for Supply Chain Tracking](Features#Register-for-Supply-Chain-Tracking) |  
| [Log Supply Chain Transactions](Features#Log-Supply-Chain-Transactions) |  
| [View Supply Chain Transactions](Features#View-Supply-Chain-Transactions) |  
| [Send business partner notifications](Features#Send-business-partner-notifications) |  
| [Individual Registration](Features#Individual-Registration) |  
| [Add roles to Individuals](Features#Add-roles-to-Individuals) |  
| [Send individuals notifications](Features#Send-individuals-notifications) |  

## Verifiable Credentials (VC) 
This is a document that is part of a network that is verifiable because you can confirm that who created or issued the document, you can confirm it hasn't been changed, you can confirm who the document belongs to, and you can confirmed that the document hasn't been cancelled or revoked. 

### Value to users  
Trusted documents like this make the exchange of information easier. This allows us to stop doing manual verification checks (e.g. if a mine presents their permit VC instead of showing a printed PDF of a Mines Act Permit, a potentially old version, there is no need to go check with the Ministry regarding its validity).  

It allows you to do a zero knowledge proof of a document. (e.g. you can let the requestor know that the GHG emissions are below a threshold without having to acknowledge the actual GHG metrics).  

Government issued documents can be verified between partners without having to go back to government and requesting that data (i.e. third parties can trust the document). This will eliminate some of the current government workload.  

Documents can be revoked by the issuer, which causes an immediate voiding of the document. Any third party trying to check its validity will know that instant that the credential is no longer valid.  No notifications or system to system transactions are required.

### Issuing a verifiable credential to The Orgbook  
* Mines Act Permit Verifiable Credential  
* GHG Emissions Verifiable Credentials  

## Register with a network  
Registration with a digital trust network is necessary to participate in the network that you are issuing, verifying and holding credentials in.

### Value to users  
This gives members of the network the means of creating business to business connections that enable the exchange of trusted data in a way that they can rely on via a digital signature (i.e. a verifiable credential).   

Each registered entity on a digital trust network is identified by a "Decentralized Identifier" (DID).

## Manage Business Partner Wallet  
A web application that allows business partners to retrieve, exchange and verify documents. 

### Value to users  
This feature is used for 
* issuing credentials, 
* sharing proof of credentials to other business connections, 
* viewing and verifying partner credentials, 
* revoking credentials you have issued previously

Government no longer has to facilitate these transactions on behalf of a Company. This puts businesses in control of their own data and documents and eliminates unnecessary bureaucracy.

### Current way this is accomplished without the feature being available
Currently there is nothing in their Digital Wallets from Government. Government is not aware of any clients who use digital wallets.  
To allow a 3rd party to access your government issued permits or government held data, you would need to do one of the following:
1. Submit a request for the information to be sent to that other 3rd party
2. Set up that 3rd party as an authorized agent of your company, so they could request it directly

## Enter B2B Agreement  
Organizations need to connect with each other before they can share verifiable credentials

### Current way this is accomplished without the feature being available  
Currently Government maintains a disparate collection of systems and databases modelled to track and enforce roles and permissions based on our limited knowledge of business to business relationships.  We rely on central registration of identity with BCeID to broker the b2b transactions where Government has a relatively small role with.   

### Value to users
* This feature enables two parties to share information directly (and privately) without the information having to pass through some other centralized service
* The connection is direct between two parties allowing for trusted communication between the two
* The choice of entering into an agreement is up to the two parties and is independent   
* Registration processes can be done once for government and the rest of government can then trust the registration event (eg. If MegaMine Inc. issues credentials to its employee who is a mine manager, the employee can come to government app, present their mine manager credential, and government can trust that they work for MegaMine Inc. as a mine manager because of the credential) 

## Credential Request from Issuer  
Once connected, organizations need to be able to invite partners to request (or request directly) credentials representing data that the organization needs.  

###  Current way this is accomplished without the feature being available 
Current credentials are mostly all hard copies, requested through a government office or through an online application form, usually requiring you to provide a couple basic pieces of identification to verify your identity  

### Value to users
Enables one entity to issue credentials to another entity (eg. permits, certifications, memberships, transactions, etc.)
e.g. ICBC could tell you that your driver's licence is ready for pick-up.  So you could go to the ICBC office and ask for your Driver's Licence
 -  By presenting a VC of the requestor (eg Company),  the requestor can request a digital version of the same authorization/document  


## Issue or Receive Credentials from Connection  
Issue credentials to partners, and hold credentials from other business partners	

###  Current way this is accomplished without the feature being available. 
With few exception the majority of things that could be done as a credential issued to the owner, are instead done as pdf copies of data that government chooses to hold, on behalf of the company or individual that owns it.	

### Value to users
Facilitates the exchange of digital credentials into private digital wallets
e.g. At the ICBC office after you were told that your DL was ready, and you went into the office and ask them for it, this feature is equivalent to the step where ICBC physically hands you the DL card and you take the card and put it into your wallet.

## Request information from a Connection  
requesting one or more pieces of information that can be proven to be issued by a trusted source	

### Current way this is accomplished without the feature being available. 
e.g. Think of a liquor store example where the cashier has to check that someone was over the legal age.  They simple show their DL and boom done. But instead try to do it without using any of their government issued credentials like the DL, Passport, or Birth Certificate. Instead you have to go login with your BCeID (assuming you have one already) to the "are they of legal age?" web application. You then submit a request to know if a person is over the legal age. The system then notifies the person that is trying to purchase liquor that they have a request to check that they are over the legal age. Click here to login and go through the verification process. Once the system has completed the verification process (video chat, bunch of personal questions, etc) the system then authorization the release of information to the liquor store cashier and the transaction completes. OK, next person in line, your turn.	

### Value to users
to show proof of things like Permits, Certifications, memberships, or anything else you may hold in a digital wallet.  If person asking for it trusts the issuer then it will be accepted. As simply as is currently possible with proving your Age with a DL, except more secure, more privacy and harder to counterfeit.

## Send business partner notifications  
Certain transactions may trigger notifications for users to approve/view/etc. verifiable credentials or data.	

### Current way this is accomplished without the feature being available. 
leverages SMTP servers, SMS services, Social network platforms and other system to system APIs like UK Notify or Common Hosted Email Service	

### Value to users  
A persistent secure connection between business partners allows them to exchange information without relying on SMTP Servers, SMS Service Providers or other central messaging portals. Eliminates the need for SMTP Servers and Email Services, SMS Text Messaging services and any other Social Networking platform where one company brokers all the messages between users.  

## Individual Registration  
Create personal Verifiable Credentials to prove identity

### Current way this is accomplished without the feature being available. 
Employees are issued an IDIR and are required to use that username password to login to everything. The username and password verification happens through the Common Logon Services which conduct verification against a central LDAP directory where access is control through siteminder services and firewall rules and security zones

### Value to users  
* Government can establish trust with Companies and when an employee of that company tries to login, they could present us with a credential that we can prove was issued by that company which we trust, and then we can give that user access as per business requirements to the system that asked for the proof. 
* When using credentials for individuals you eliminate the use of IDIR and BCeID, and all its supporting authentication infrastructure.
* This simplifies the system architecture of every single application in Government.
* Removes our reliance on systems like WebADE for authorization and tracking which users are linked to which companies.
* Managing who is an agent of your company is self-sovereign decision that can be made without notifying government.

## Add roles to Individuals  
allow for administration roles.  The business owner or Director of the organization will have the ability to assign roles and permissions to its employees for the management of credentials	

### Current way this is accomplished without the feature being available. 
This function is currently represented by the various administrative permissions management functions for all of the software applications across government.  For example if there was a role called "Mines Inspector" and 3 software applications had features for Mines Inspectors, then each system at login would need to check somewhere like an IDIR group that contains the list of all the Mines Inspectors.  But the systems might also have created their own groups within a database that they use instead.	

### Value to users
Restrict abilities of individuals within a company so they can self-serve better. Allows for the creation of roles like hiring manager who could issue a credential to the newly hired employees with all the relevant information about their employment, which they may be asked for by various establishments that want proof such as mortgage companies, banks, landlords, or universities.  

## Send individuals notifications   
Send "sign-up" or other notifications to individuals	

### Current way this is accomplished without the feature being available. 
This is currently accomplished with email, sms, social networking platforms, or messaging APIs within systems	

### Value to users  
Messages between individuals can be conducted with digital trust. You can prove you received information from a trusted person. You can be certain that you are sending information to the right person. The information never goes through a central service where others such as database admins, or system admins may be able to access the data. 



# Research Areas 
## Register for Supply Chain Tracking  
Organizations register to have certain transactions made public to provide insight into their part of the supply chain.	

### Value to users  
Provide connection to track transactions and data which will then be tracked to provide transparency in the supply chain.

## Log Supply Chain Transactions  
When supply chain related transactions occur, log them in the Supply Chain Registry	

### Value to users  
Provide visibility into supply chain

## View Supply Chain Transactions  
Purchase and Sale of materials can be tracked in the form of a respective verifiable credential. These types of transactions can be highlighted and used as a supply chain linkage.

### Value to users
This ledger of transactions can be used to link the sale of goods to a destination, or can link the material of a consumer good to it's source component materials
