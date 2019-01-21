## login

Use the login function to log in with user credentials and obtain a token.

### Usage
```python
import megalib
x = megalib.login(user, pasw, tfa, prod)
```

### Arguments
```
user = string | username
pasw = string | password
tfa = integer | two-factor authentication
prod = boolean | environment | true = https://api.megaport.com, false = https://api-staging.megaport.com
```

### Response
A successful login will return a tuple containing two objects. Object 0 contains all information created by the requests function. Object 1 contains the header which can be used for authenticating subsequent API calls. 

### Example
```python
import megalib
x = megalib.login('user@example.com', '''password''', tfa=123456, prod=False)
print(x[0].status_code)
print(x[1])
```
``output``
```python
200
{'X-Auth-Token': 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx', 'Content-Type': 'application/json'}
```

### Megaport API documentation

[Login with user details](https://dev.megaport.com/#security-login-with-user-details)