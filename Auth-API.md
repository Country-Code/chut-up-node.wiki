### Auth Base URL :
* `/api/auth`
***
### Register User
- URL: `POST /register`
- Description: Register a new user.
- Request Body:
> ```json
>   {
>     "fullname": "string",
>     "email": "string",
>     "password": "string",
>     "roles": "array-opt",
>     "image": "string-opt"
>   }
> ```
Response:
>onSuccess:
>>* http status : 201
>>* body : 
> > > ```json
> > >     "user": {
> > >         "_id": "string",
> > >         "fullname": "string",
> > >         "email": "string",
> > >         "password": "string",
> > >         "roles": ["string"],
> > >         "image": "string"
> > >     },
> > >     "token": "jwt-data"
> > > ```
>onError:
>>case 1 : email already exists
>>>* http status : 400
>>>* body : 
> > > > ```json
> > > > {
> > > >     "message": "User already exists",
> > > >     "status": "KO"
> > > > }
> > > > ```
>>case 2 : some fields are not valid
>>>* http status : 400
>>>* body : 
> > > > ```json
> > > > {
> > > >     "message": "User validation failed: <Costimised message>!",
> > > >     "status": "KO"
> > > > }
> > > > ```
>>case 3 : error occured while creating the user in the database
>>>* http status : 400
>>>* body : 
> > > > ```json
> > > > {
> > > >     "message": "Error while creating the user!",
> > > >     "status": "KO"
> > > > }
> > > > ```
>>case 4 : other error
>>>* http status : 500
>>>* body : 
> > > > ```json
> > > > {
> > > >     "message": "<the occured error message>",
> > > >     "status": "KO"
> > > > }
> > > > ```
***

### Login User
- URL: POST /login
- Description: User login.
- Request Body:
> ```json
>     {
>     "email": "string",
>     "password": "string"
>     }
> ```
Response:
>onSuccess:
>>* http status : 200
>>* body : 
> > > ```json
> > >     "user": {
> > >         "_id": "string",
> > >         "fullname": "string",
> > >         "email": "string",
> > >         "password": "string",
> > >         "roles": ["string"],
> > >         "image": "string"
> > >     },
> > >     "token": "jwt-data"
> > > ```
>onError:
>>case 1 : email already exists
>>>* http status : 400
>>>* body : 
> > > ```json
> > > {
> > >     "message": "User already exists",
> > >     "status": "KO"
> > > }
> > > ```
***

### Forgot Password
- URL: POST /password-forgoten
- Description: demand to send an email to the user with the email adrress set in the body
- Request Body:
> ```json
>   {
>     "email": "string"
>   }
> ```
Response:
>onSuccess:
>>* http status : 200
>>* body : 
> > > ```json
> > >   {
> > >     "message": "string",
> > >     "email": "string",
> > >     "status": "SUCCESS"
> > >   }
> > > ```
>onError:
>>case 1 : client with the the provided email doesn't exist!
>>>* http status : 404
>>>* body : 
> > > ```json
> > > {
> > >     "message": "The user not found!",
> > >     "status": "KO"
> > > }
> > > ```
>>case 2 : other error
>>>* http status : 500
>>>* body : 
> > > ```json
> > > {
> > >     "message": "<the occured error message>",
> > >     "status": "KO"
> > > }
> > > ```
***

### Reset password
- URL: POST /reset-password
- Description: edit the current user password with a token provided in an email.
- body : 
> ```json
> {
>     "resetPasswordToken": "348845cc-8ca3-44cc-a226-1caadd6cf4eb",
>     "newPassword": "string"
> }
> ```
Response : see 'POST /password-forgoten' is similar.