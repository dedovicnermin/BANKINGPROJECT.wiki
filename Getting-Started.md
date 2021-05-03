# Getting Started

1. Clone repo
2. run command `mvn clean install`
    * Ensure you're inside the project root directory
3. run command `docker-compose up --build` 
    * Spins up all containers needed (microservices, kafka/zookeeper, postgresql)
4. insert dummy data into both persistence applications by running the script file `bin/insertDummyValues.sh`
5. open and use preferred API development tool
    * I used Postman
6. fire away get/post requests to rest application endpoints
    * endpoints listed below



# REST Application Endpoints

Endpoint `http://localhost:8080`     | HTTP Request | Functionality | Request Body 
------------ | ------------- | ---------- | --------
/balance                      | GET  | given `BalanceMessage` json, will retrieve user balance.                  | BalanceMessage Body Example
/funds/transfer               | POST | given `TransferMessage` json, will attempt to process the fund transfer.  | TransferMessage Body Example
/transfer/status/${messageId} | GET  | given a `TransferMessage` messageId, will return the status of that transfer. | Use URL instead



## BalanceMessage Body Example

```json 
{
    "accountNumber": 1,
    "routingNumber": 1,
    "balance": "0.00",
    "errors": false
}
```
> Note: response returns error flag set to `true` when account not registered in database
>> _i.e. Account( accountNumber : 1 , routingNumber : 111 ) nonexistent in database_



## TransferMessage Body Example

### Single Bank Transfer (1 routing present)
```json
{
    "messageId": 0,
    "creditor": {
        "accountNumber": 9,
        "routingNumber": 222
    },
    "debtor": {
        "accountNumber": 10,
        "routingNumber": 222
    },
    "date": "03-15-2021",
    "amount": "120.00",
    "memo": "Single bank test"
}
```
> Returns message signifying if the transfer request has been successfully produced to Kafka broker 
>> return includes `messageId` that can be used to check the _/transfer/status/`messageId`_ endpoint

### Two Bank Transfer (2 routings present)

```json
{
    "messageId": 0,
    "creditor": {
        "accountNumber": 1,
        "routingNumber": 111
    },
    "debtor": {
        "accountNumber": 6,
        "routingNumber": 222
    },
    "date": "03-15-2020",
    "amount": "20",
    "memo": "two bank test"

}
```





