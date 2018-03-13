Welcome to the infusionsoft-php wiki(Draft)!

# Table of index

1. Installation
2. API preparation
3. Authentications
4. Making request


# 1. Installation
How to install infusionsoft-php to your application?
- Composer


# 2. API preparation
Steps to connect InfusionSoft to your application
- Create InfusionSoft developer account
- Register your application and get "clientKey" and "clientSecret"


# 3. Authentications
- Request a new token
- Refresh token

# 4. Making request
- ## REST API
1. Appointment
2. Contact
- ### Methods
## addWithDupCheck()
- ### addWithDupCheck() example
`$contact = array('FirstName' => 'Victor', 'LastName' => 'Burgos', 'Email' => 'victorburgos@sampledomain.com');`

`$cid = $infusionsoft->contacts->addWithDupCheck($contact, 'Email');`

## findByEmail()
Retrieves an array with all contacts with the given email address. This searches the Email, Email 2, and Email 3 fields
+ email: string **(required)**
    * The email address to search with
+ selectedFields: array **(required)**
    * The contact fields you would like returned
### findByEmail() example
`$selectedFields = array("Id");`

`$email = 'johndoe@testdomain.com';`

`$cid = $infusionsoft->contacts->findByEmail($email, $selectedFields);`

3. Custom Field
4. Order
5.  Product
6. Tag
7. Task
8. Transactions


- ## XML-RPC
1. Data
- ### findByField(). Example
`infusionsoft->data()->findByField('Company', 10 , 0, 'Company', 'Test company name' , ['AccountId','Company'])`
- ### add(). Example
`infusionsoft->data()->add('Company', ['Company'=>'Test company name'])`
