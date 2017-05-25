Welcome to the apimodeules wiki!
/api/user/edit
/api/user/resetpassword
/api/user/deactivate

# End point https://apimodeules.herokuapp.com/
## 1. Signup
Send `POST` request to `/user/signup` 
#### Parameter
* firstname (String)
* lastname (String)
* dob (date) `DD-MMM-YYYY`
* email (String)
* phone (String)
* password (String)

**Example:**
````
curl -X POST \
-H 'Content-Type: application/json' \
-H "AUTHORIZATION:  \
https://apimodeules.herokuapp.com/user/signup
````
**Response:**
````    
 {
   "code": 200,
   "status": "success",
   "message": "User created successfully"
 }
````

## 2. Signin
Send `POST` request to `/user/signin` 
#### Parameter
* email (String) or * phone (number)
* password (String) 

**Example:**
````
curl -X POST \
-H 'Content-Type: application/json' \
-H "AUTHORIZATION:  \
https://apimodeules.herokuapp.com/user/signin
````
**Response:**
````    
{
  "code": 200,
  "status": "Success",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6ImFsZXhAZ21haWwuY29tIiwicGFzc3dvcmQiOiJhbGV4MTIzNCIsImlhdCI6MTQ5NTcxODM3NCwiZXhwIjoxNDk4MzEwMzc0fQ.uPVlwL6TV0jatYcPqvpnoW7pVJyvVXbcB_bQniGUyHA",
  "userData": {
    "firstname": "alex",
    "lastname": "test",
    "dob": "30/apr/1994",
    "email": "alex@gmail.com",
    "phone": "9099414492",
    "createdAt": "2017-05-25T12:10:57.698Z"
  },
  "message": "Authorised User!"
}
````

## 3. Forgot Password
Send `POST` request to `/user/forgotpassword` 
#### Parameter
* email (String)

**Example:**
````
curl -X POST \
-H 'Content-Type: application/json' \
-H "AUTHORIZATION:  \
https://apimodeules.herokuapp.com/user/forgotpassword
````
**Response:**
````    
{
  "code": 200,
  "status": "success",
  "message": "OPT send successfully"
}
````

## 4. Reset Password
Send `POST` request to `/api/user/resetpassword` 
#### Parameter
* token (String)
* password (String)
* newpassword (String)

**Example:**
````
curl -X POST \
-H 'Content-Type: application/json' \
-H "AUTHORIZATION:  \
https://apimodeules.herokuapp.com/api/user/resetpassword
````
**Response:**
````    
{
  "code": 200,
  "status": "success",
  "message": "Password successfully changed"
}
````

## 5. Deactivate
Send `POST` request to `/api/user/deactivate` 
#### Parameter
* token (String)
* password (String)

**Example:**
````
curl -X POST \
-H 'Content-Type: application/json' \
-H "AUTHORIZATION:  \
https://apimodeules.herokuapp.com/api/user/deactivate
````
**Response:**
````    
{
  "code": 200,
  "status": "success",
  "message": "Account deactive"
}
````
## 6. Edit
Send `POST` request to `api/user/edit` 
#### Parameter
* token (String)
* firstname (String)
* lastname (String)
* dob (date) `DD-MMM-YYYY`
* email (String)
* phone (String)

**Example:**
````
curl -X POST \
-H 'Content-Type: application/json' \
-H "AUTHORIZATION:  \
https://apimodeules.herokuapp.com/api/user/edit
````
**Response:**
````    
 {
  "code": 200,
  "status": "success",
  "message": "User details updated successfully"
}
````