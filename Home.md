# BANKING PROJECT 

## Description
A multi-module maven project with micro-services leveraging event-driven programming. Main goal of the application is to resemble a real-time banking/payment application. Notable applications that reflect the goal of the project include _Zelle_ or _Venmo_, in which payments are correctly routed and updated into valid accounts. This project relies heavily on leveraging **Spring Boot, Spring Cloud, Kafka API, and Kafka Streams API** to achieve event-driven functionality. 





## Usage

Using this application, one can:
* Retrieve account balance for an existing account 
* Transfer funds / send money to other accounts 
    * both native & non-native banks
* Retrieve the status of transfers made. 


## Features
BANKINGPROJECT will ensure: 
* A transfer request never gets persisted twice.
* Messages will route to the bank with corresponding routing number.
* State store of all transfer requests are accurate.
* REST application is notified when bank(s) are unable to persist fund transactions.
* REST application produces the initial `TransferMessage` at most once.
* Account balances are correctly updated on each transfer.
* One will not have to start each application one by one. Instead, use the `docker-compose.yml` file provided.



