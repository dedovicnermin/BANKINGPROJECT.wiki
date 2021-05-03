# Balance Update Requests

![image](https://user-images.githubusercontent.com/62862650/116915446-a2c25b80-ac11-11eb-9724-bbc96f995945.png)
> Using Kafka's `ReplyingKafkaTemplate`, rest produces the balance request and waits for the response from transformer. This is made possible by ensuring correlationId (within record metadata) remains intact throughout the process. 

# Single Bank Transfer Requests
![image](https://user-images.githubusercontent.com/62862650/116915572-cdacaf80-ac11-11eb-90bd-8bd8cbeffe09.png)
> TransferMessage will reach the router application, 'upserting' the state of the request and correctly routing to the bank with the matching routing number. Banks are then able to determine the final state ( _PERSISTED / FAILED_ ) of the transfer and potentially persist transfer into database / update balances. 


# Two Bank Transfer Request

![image](https://user-images.githubusercontent.com/62862650/116915603-d7ceae00-ac11-11eb-8416-d9cda0b9fd23.png)
> Router acknowledges two different routing numbers and checks if it can proceed processing. Routing numbers - **111** & **222** are the only valid routing numbers at this moment. Router will then request the debtor's bank to validate the account before continuing with creditor account validation. On successful validation, Router will 'upsert' the state to _PERSISTED_ and fan out the original `TransferMessage` to both banks. Transaction is then persisted and balances are updated.