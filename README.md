## TASKS MANAGEMENT APPLICATION 

### Project Structure :
- node_modules 
- ├── src/
   ├── controllers/
   |       └──auth.controller.js
   |       └──project.controller.js
   |
   ├── models/
   |       └──Users.js
   |       └──Projects.js
   |
   ├── middlewares/
   |       └──auth.js
   |       └──notfound.js
   |       └──error.js 
   ├── routes/
   |       └──auth.route.js
   |       └──projects.route.js
   |
   ├── plugin/
   |       └──paginate.js
   |       
   ├── test/
   |       └──tokens.js
   |       └──password.js
   |
   ├── utils/
   |       └──cookieService.js
   |       └──tokenService.js
   |       └──passwordService.js
   ├── app.js

- .env
- package-lock.json
- package.json
- validate.txt


## Required Libraries : 

- Express.js : This is the library for creating a local Express Server 

- dotenv : This is the library required to access confidential data stored within the env file 

- mongoose : This is the library required to access the MongoDB DataBase 

- morgan : This library enable us to obtain additional information related to the data we receive from the response 

- nodemon : This library makes the execution of a Node.js project synchronized with the updates we add to the code

- cookie-parser : This library enable us to store the data we send by the request within cookies to be returned to the response when requested

- JWT(Json Web Token) : THis library is used to generate (Token) for each user added to the database 

- bcryptjs : This library is used to encryption the data especially passwords

## Mongoose Schema :

### User Mongoose Schema |  ### Porjects Mongoose Schema
- name : Sting           | - title : String

- email : Sting with
 validation              | - user : [array]

- password : function    |

- role : String          |

- projects = [array]     |

- isVerified : boolean
(defaulr : false)        |

- isLocked : boolean 
(default:false)          |

- failed.oginAttempts:
Object                   |

## API Documentation Format For Users :

### POST /api/auth/register :
- Method: POST
- Description: Create a new user account
- Authentication: Not required
- Request Body: 
  - name (string, required)
  - email (string, required, must be unique)
  - password (string, required, minimum 6 characters)
- Response Success (201): 
  { success: true, message: "User registered successfully", data: { user: {...}, token: "..." } }
- Response Errors:
  - 400: { success: false, error: "Email already exists" }
  - 400: { success: false, error: "Password must be at least 6 characters" }
  - 400: { success: false, error: "All fields are required" }
  - 500 : { success: false, error: "error.message" }
- Potential User Mistakes:
  - Submitting without filling all required fields
  - Using an email that already exists
  - Entering a weak password
  - Internal Server Error

### POST /api/auth/login :
- Method: POST
- Description: login to user's account
- Authentication: Not required
- Request Body: 
  - email (string, required, must be unique)
  - password (string, required, minimum 8 characters)
- Response Success (200): 
  { success: true, message: "User login successfully", data: { user: {id , email , role} , token: "..." }}
- Response Errors:
  - 404: { success: false, error: "Failed Login" }
  - 400: { success: false, error: "Invalid Password" }
  - 400: { success: false, error: "All fields are required" }
  - 500 : { success: false, error: "error.message" }
- Potential User Mistakes:
  - Submitting without filling all required fields
  - Using an email is not exists
  - Entering a wrong password
  - Internal Server Error

### POST /api/auth/logout :
- Method: POST
- Description: logout from user's account
- Authentication: required
- Response Success (200): 
  { success: true, message: "User logout successfully" }
- Response Errors:
  - 500 : { success: false, error: "error.message" }
- Potential User Mistakes:
  - Internal Server Error

### POST api/auth/refreshToken :
- Method: POST
- Description: Refresh Token for user's account
- Authentication:  required
- Response Success (200): 
  { success: true,{message: "Tokens Refreshed Successfully"},  {token: "..." } }
- Response Errors:
  - 404: { success: false, error: "Failed Login" }
  - 400: { success: false, error: "Invalid Password" }
  - 400: { success: false, error: "All fields are required" }
  - 500 : { success: false, error: "error.message" }
- Potential User Mistakes:
  - Submitting without filling all required fields
  - Using an email is not exists
  - Entering a wrong password
  - Internal Server Error

### GET api/getusers :
- Method: GET
- Method : paginate
- Description: Get All Users
- Authentication: Not required
- Response Success (200): 
  { success: true, message: "User registered successfully", data: { users } }
- Response Errors:
  - 500 : { success: false, error: "error.message" }
  - 400: { success: false, error: "User Not Found" }
- Potential User Mistakes:
  - Internal Server Error

### GET api/getusers/:id :
- Method: GET
- Method : paginate
- Description: Get User By his ID
- Authentication: Not required
- Request params : id 
- Response Success (200): 
  { success: true, message: "User registered successfully", data: { user } }
- Response Errors:
  - 500 : { success: false, error: "error.message" }
  - 400: { success: false, error: "User Not Found" }
- Potential User Mistakes:
  - Internal Server Error
  - Get User Not Found


### Delete api/deleteuser/:id :
- Method: Delete
- Description: Delete User by his Id
- Authentication: Not required
- Request params : id 
- Response Success (200): 
  { success: true, message: "User registered successfully", data: { removeuser } }
- Response Errors:
  - 500 : { success: false, error: "error.message" }
  - 400: { success: false, error: "User Not Found" }
- Potential User Mistakes:
  - Internal Server Error
  - delete User Not Found

### POST api/user/projects/:id :
- Method: POST
- Description: add projects to user
- Authentication: Not required
- Request params : id 
- Request Body: 
  - title (string, required)
  - user (array, required)
- Response Success (201): 
  { success: true, message: "User registered successfully", data: { title , user } }
- Response Errors:
  - 500 : { success: false, error: "error.message" }
  - 400: { success: false, error: "user Not exists" }
  - 400: { success: false, error: "project hasn't title" }
- Potential User Mistakes:
  - User Not 
  - don't Enter a title for project
  - Internal Server Error

### Delete api/user/deleteprojects/:id :
- Method: Delete
- Description: delete projects from user
- Authentication: Not required
- Request params : id 
- Response Success (201): 
  { success: true, message: "User registered successfully", data: { removeproject } }
- Response Errors:
  - 500 : { success: false, error: "error.message" }
  - 400: { success: false, error: "user Not exists" }
  - 400: { success: false, error: "project Not exists" }
- Potential User Mistakes:
  - User Not Found
  - Project Not Found
  - Internal Server Error

## MiddleWares For App :
├── src/
   |
   ├── middlewares/
   |       └──auth.js
   |       └──notfound.js
   |       └──error.js 

### auth.js :
- Authentication :
   - requireAuth (Funsction) :
    * get token from request (access) .
    * verify the token (age, valid) .
    * decoded the token to get user details .
    * store date to use it next

- Authorization :
  - auhtorize (HOF Function) : 
    * verify from user's role .
    * use data to next  . 


### error.js :
- handleError (Function) :
* To send Internal Server Error message with Status (500) .

### notfound.js :
- notFound (Function) : 
* To send Not Exists elements Error message with Status (404) .

## JWT implementation strategy and protected routes :
- ├── src/
   ├── test/
   |       └──tokens.js
   |       └──password.js
   |
   ├── utils/
   |       └──cookieService.js
   |       └──tokenService.js
   |       └──passwordService.js

### cookieService.js : 
#### include :
- Class Object : CookieService () , includes many Functions :
* setAccessToken(res, token) : to create access Token and give it an age and store it in cookies by cookie - parser library .

* setRefreshToken(res, token) : to Refresh Token in cookies by cookie - parser library .

* clearTokens(res) : to remove the Token from cookies by cookie - parser library.

* getAccessToken(req) : to get access Token from cookies by cookie - parser library.

* getRefreshToken(req) : to get refresh Token from cookies by cookie - parser library .

### tokenService.js :
#### include :
- Class Object : TokenService () , includes many Functions :

* genrateAccessToken(payload) : to get access Token from payload and hash it for more security by Store it in secret key by jsonwebtoken library.

*  genrateRefreshToken(payload) : to refresh access Token from payload and hash it for more security by Store it in secret key by jsonwebtoken library.

* verifyAccessToken(token) : to verify the validity of access to the Token by jsonwebtoken library.

* verifyRefreshToken(token) :  to verify the validity of refresh to the Token by jsonwebtoken library.