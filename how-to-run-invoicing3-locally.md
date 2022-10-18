## Introduction 
Invoicing3 is open source web3/blockchain invoicing project based on microservice, it has many services, currently, `API-gateway`, `IAM`, `catalogue` and `Invoicing` are services under development

### API-Gateway 
Our API Gateway is Nodejs/Nestjs https://nestjs.com/ based Project it acts as an entry point for all microservices and handles logging authentication and authorization, You can find it here https://github.com/invoicing3/api-gateway
### IAM 
identity and access management is also Nestjs based, responsible for storing users, companies, roles and permissions 

### Catalog 
responsible for handling Products, Services and Categories for Companies 

### Invoicing 
Laravel Based Project responsible for handling and storing invoices


## Requirements 
You need to have Docker running locally 


## how to start 
1. Make new Directory for example 
```
mkdir ~/workspace/invoicing3
```
2. Clone This repo https://github.com/invoicing3/local-development into the new directory 
```
git clone https://github.com/invoicing3/local-development ~/workspace/invoicing3/local-development
```
3. run up.sh 
```
chmod +x ~/workspace/invoicing3/local-development/up.sh
~/workspace/invoicing3/local-development/up.sh
```

### running services 
1. api gateway will be running on port 3000
HTTP://locallhost:3000/api
You should see documentation for all endpoints defined in api gateway 
