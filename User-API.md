### User Base URL :
* `/api/users`
***

### Get Profile
- URL: GET /profile
- Description: get the current user data.
- Request headers: `authorization: Bearer <jwt>`
- Response:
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
***

### Edit Profile
- URL: PUT /profile
- Description: edit the current user data.
- Request headers: `authorization: Bearer <jwt>`
- Response : see Get profile. is similar.
***

### Delete Profile
- URL: DELETE /profile
- Description: delete the current user from the DB.
- Request headers: `authorization: Bearer <jwt>`
- Response : see Edit profile. is similar.
***

### Get all users
- URL: get /
- Description: retrieve the hole list of user from the DB.
- Request headers: `authorization: Bearer <jwt>`
- Response : see Get profile. is similar.