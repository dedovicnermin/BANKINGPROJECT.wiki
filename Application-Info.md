# Breakdown 


## Rest Application
* Leverages Spring Boot & Kafka API.
* Starting point for all functionality.
* Handles interaction with clients/users.
* Listens for and consumes error messages sent by down-streams applications. 
* Communicates with:
    * Transformer-Streams
        * on balance and transfer requests.
    * Router-Streams
        * on transfer status requests.



## Transformer-Streams Application
* Leverages Spring Cloud & Kafka-Streams API.
* Handles the transformation of POJO's to XML Strings and vice versa.
* Communicates with:
    * Router-Streams application
        * on balance requests
        * on transfer requests
    * Persistence Applications
        * on responses relating to balance requests
    * Rest application
        * on balance request replies
        * on potential errors during transformation

## Router-Streams Application
* Leverages Spring Cloud & Kafka-Streams API.
* Handles:
    * The routing of transfer / balance requests.
    * The processing / routing of two-bank transfer requests
    * The state of transfer requests sent
* Communicates with:
    * Rest Application
        * on potential errors during routing / processing 
        * on transfer status requests
    * Persistence Applications
        * on balance requests, single-bank transfer requests, and two-bank transfer requests / validation



## Persistence Application (1 & 2)
* Leverages Spring Boot, Kafka API, and Postgresql.
* Handles: 
    * Account validation
    * Persisting Transfer requests
    * Updating account balances
    * Idempotent consumption of transfer requests
    * Mapping account balances to `BalanceMessage` POJOs sent.
* Communicates with:
    * Router-Streams Application
        * on transfer and balance requests
        * on account/user validation
    * Transformer-Streams Application 
        * on balance request responses
    * REST
        * on potential errors during processing of TransferRequests
> NOTE: Persistence application can represent more than one bank. Each instance of a Persistence application should have a unique routing number associated with it. 
>> i.e. 
persistence_1 : 111   /   persistence_2 : 222   /   persistence_X : xxx
    