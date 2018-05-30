# User requests

## Register

used to register new user
### the route
```
post   /users/register
```
### body should contain
```
{
name: String,
email: String,
password: String,
username: String
}
```
## Authenticate

used to login
### the route
```
post   /users/authenticate
```
### body should contain
```
{
password: String,
username: String
}
```
returns the token and user information
## Validate

used to verify the email
### the route
```
get  /users/validate?token="the generated code"
```
redirects to the webpage

## Profile

used to get the profile of the user
### the route
```
get   /users/profile
```
### Header should contain
```
Authorization : the token generated
```
## Update product

used to register a new product to the user
### the route
```
post   /users/update
```
### body should contain
```
{
id: the random number generated
details:{
name:String,
body:String
}
```
### Header should contain
```
Authorization : the token generated
```
## Validate number of users
used to limit the number of users per account
### the route
```
post /users/validateconnection
```
### Body should contain
```
ip:String
```
### Header should contain
```
Authorization : the token generated
```
## Logout all devices
used to logout all the devices from the account
### the route
```
put /users/logoutalldevices
```


### Header should contain
```
Authorization : the token generated
```

# Product requests

## Get product

used to get info of a product
### the route
```
post   /users/getproduct
```
### body should contain
```
{
id: String,
}
```
### Header should contain
```
Authorization : the token generated
```
## Add product

used to add a new product
### the route
```
post   /users/addproduct
```
### body should contain
```
{
name: String,
id: String
}
```
### Header should contain
```
Authorization : the token generated
```
