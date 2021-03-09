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

## Issue or Receive Credentials from Connection  

## Request information from a Connection  

## Register for Supply Chain Tracking  

## Log Supply Chain Transactions  

## View Supply Chain Transactions  

## Send business partner notifications  

## Individual Registration  

## Add roles to Individuals   

## Send individuals notifications   

