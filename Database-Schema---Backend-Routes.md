![](https://res.cloudinary.com/dbu0tmeuc/image/upload/v1622667634/openCycleProject/open-cycle-project_rctun0.png)

[DB Diagram Link ](https://dbdiagram.io/d/60b65cb9b29a09603d1781cb)

## Backend Routes 

***
### Company
GET /api/company/:id
* _Returns info for company and all product names for that company_

POST /api/company/:id/products
* _Creates a new product for specified company_

### Auth
GET /api/auth
* _Returns the information for the logged in company_

POST /api/auth/login
* _Logs in a company_

DELETE /api/auth/logout
* _Logs out a company_

POST /api/auth/signup
* _Signs up a new company_

### Products
GET /api/products/:id
* _Returns all info for specified product_

PUT /api/products/:id
* _Updates a product_

DELETE /api/products/:id
* _Deletes a product_

### Consumer
GET /api/consumer/:id
* _Returns info for user_

POST /api/consumer/:id/follows
* _Creates a new follow for specified consumer/company_

### Consumer_Auth
GET /api/consumer_auth
* _Returns the information for the logged in consumer_

POST /api/consumer_auth/login
* _Logs in a consumer_

DELETE /api/consumer_auth/logout
* _Logs out a consumer_

POST /api/consumer_auth/signup
* _Signs up a new consumer_

### Follows
DELETE /api/follows/:id
* _Deletes a follow_




