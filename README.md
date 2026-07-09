# 06library-management-system
    This is a library management API Backend for the management user and the books

# Routes and the EndPoints

## /users
GET: Get all the list of user in the system
POST: Create a new user or Resister new user

## /user/{id}
GET: Get a user by their ID
PUT: updating a user by their ID 
DELETE: Deleting a user by their ID (Check if the user still has an issueed book ) && {if there any fine/penalty to be collected}

## /user/subscription-details/{ID}
GET: Get a user subscrtion details by their ID
    >> Date of subscrition 
    >> Valid Till?
    >> Fine if any?

## /books
GET: Get all the books in the system
POST: Add a new book in the system

## /books{ID}
GET: Get a book by its ID
PUT: Update a book by its ID
DELETE: Delete a book by its ID

## /books/issued
GET: Get All the issued books

## /books/issued/withFine
GET: All issued books with their fine amount

### Subscription Types
    >> Basic (3 Months)
    >> Standard (6 Months)
    >> Premium (12 Months)

>> if the user missed renewel date, then user should be collected with $100
>> if the user missing subscription, then user expected to pay $100
>> if the user missing both renewel & subscription, then amount should be collected $200


## Commands
npm init
npm i express
npm i nodemon --save-dev