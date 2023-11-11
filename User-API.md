### User Base URL :
* `/api/users`
***
### Register User
- URL: `POST /`
- Description: Register a new user.
- Request Body:
> ```json
>   {
>     "fullname": "string",
>     "email": "string",
>     "password": "string",
>     "isAdmin": "boolean-opt",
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
> > >         "isAdmin": "boolean",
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
URL: POST /login
Description: User login.
Request Body:
> ```json
>     {
>     "email": "string",
>     "password": "string"
>     }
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
> > >         "isAdmin": "boolean",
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
### Get Profile
URL: GET /profile
Description: get the current user data.
Request headers: `authorization: Bearer <jwt>`
Response:
>onSuccess:
>>* http status : 200
>>* body : 
> > > ```json
> > >     "user": {
> > >         "_id": "string",
> > >         "fullname": "string",
> > >         "email": "string",
> > >         "isAdmin": "boolean",
> > >         "image": "string"
> > >     },
> > >     "token": "jwt-data"
> > > ```
>onError:
>>case 1 : client with the id in the provided jwt doesn't exist!
>>>* http status : 404
>>>* body : 
> > > ```json
> > > {
> > >     "message": "The user not found!",
> > >     "status": "KO"
> > > }
> > > ```
>>case 2 : other error
>>>* http status : 404
>>>* body : 
> > > ```json
> > > {
> > >     "message": "<the occured error message>",
> > >     "status": "KO"
> > > }
> > > ```

### Edit Profile
URL: PUT /profile
Description: edit the current user data.
Request headers: `authorization: Bearer <jwt>`
Response : see Get profile. is similar.

### Delete Profile
URL: DELETE /profile
Description: delete the current user from the DB.
Request headers: `authorization: Bearer <jwt>`
Response : see Edit profile. is similar.


### Get all users
URL: get /profile
Description: delete the current user from the DB.
Request headers: `authorization: Bearer <jwt>`
Response : see Edit profile. is similar.