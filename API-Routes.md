# Routes  
There exist multiple routes that can be invoked in the API. Most of them are considered to be `private`. By `private`, we mean that you need to be logged in, a.k.a. have a valid web token attached to your session to be accessible. All routes are defined as:

| Method        | Route              | Type    | Description                                       | 
|---------------|--------------------|---------|---------------------------------------------------|
| POST          | api/auth/user      | Public  |Example                                            |  

### Expected fields
- example
- of
- fields
- needed

### Returns
```json
{}
```


# Authorization
| Method        | Route              | Type    | Description                                       | 
|---------------|--------------------|---------|---------------------------------------------------|
| POST          | api/auth/login      | Public  |Logs in a user by providing them with a valid JWT  |  

### Expected fields
- email
- password

### Returns
```json
{
  "token": "This is what frontend needs."
  "user" {
     "id"
     "name"
     "email"       
}
```
---
| Method        | Route              | Type    | Description                                       | 
|---------------|--------------------|---------|---------------------------------------------------|
| POST          | api/auth/user      | Private |Get the user data of the currently logged in user  |  

### Expected fields
N/A
### Returns
```json
{
    "_id": "MongoDb ObjectID",
    "name": "Testersen",
    "email": "email@email.com",
    "registeredDate": "2019-10-08T13:45:19.701Z"    
}
```

# User
| Method        | Route              | Type    | Description                                       | 
|---------------|--------------------|---------|---------------------------------------------------|
| POST          | api/user/register  | Public (Will be private in the future  |Creates a new and saves it to the database.  |  

### Expected fields
- email
- password
- name

### Returns
```json
{
  "token": "This is what frontend needs."
  "user" {
     "id"
     "name"
     "email"       
}
```

# Cases
| Method        | Route              | Type    | Description                                       | 
|---------------|--------------------|---------|---------------------------------------------------|
| POST          | api/case/add       | Private |Creates a new case and saves it to the database.  |  

### Expected fields (All are **required**)
- idNumber (String)
- priority (Number)
- isChildrenCase (Boolean)
- startupDate (Date)
- registeredDate (Date)
- category (String)
- district (String)
- description (String)
- referredFrom (String)
- important (Boolean)

### Returns
```json
{
  "msg": "Status message",
  "caseId": "MongoDB ObjectID of created case" 
}
```
---
| Method        | Route              | Type    | Description                                       | 
|---------------|--------------------|---------|---------------------------------------------------|
| PUT          | api/case/update/:id       | Private | Update a case based on its MongoDB ObjectId.  Only the fields provided will be updated. All fields can be updated. |  

### Expected fields (All are **optional**)
Check the [Case model](API-Models#case)

### Returns
```json
{
  "msg": "Status message",
  "caseId": "MongoDB ObjectID of updated case" 
}
```
---
| Method        | Route              | Type    | Description                                       | 
|---------------|--------------------|---------|---------------------------------------------------|
| GET          | api/case/list       | Private | Get all cases in the database. |  

### Expected fields
N/A

### Returns
Check the [Case model](API-Models#case)

---

| Method        | Route              | Type    | Description                                       | 
|---------------|--------------------|---------|---------------------------------------------------|
| GET          | api/case/:id       | Private | Get case by its MongoDB ObjectID |  

### Expected fields
ID is provided in the params.

### Returns
Check the [Case model](API-Models#case)

---

| Method        | Route              | Type    | Description                                       | 
|---------------|--------------------|---------|---------------------------------------------------|
| GET          | api/case/idNumber/:id       | Private | Get all cases with given ID number|  

### Expected fields
An ID number is provided in the params

### Returns
Array of `Case` in JSON format. Check the [Case model](API-Models#case)

---

| Method        | Route              | Type    | Description                                       | 
|---------------|--------------------|---------|---------------------------------------------------|
| PUT          | api/case/updateCaseState/:id       | Private | Update only the state of a case|  

This route is used to assign and remove users from a case.

### Expected fields
- An ID number
- The new state (0 or 1)
- MongoDB ObjectID of the person the case should be assigned to.

### Returns
Nothing

---

| Method        | Route              | Type    | Description                                       | 
|---------------|--------------------|---------|---------------------------------------------------|
| POST          | api/case/waitingTime       | Private | Calculate the estimated waiting time for a case.|  

### Expected fields
- A priority.
- A district.
- If the case is a children type of case, or regular.
- The date the case is registered.

### Returns
The estimated waiting time and deviation for the given case.