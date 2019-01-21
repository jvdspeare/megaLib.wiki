## login

Log in with user credentials to obtain a token.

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
```
login.token
```
```
xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

### Example
```python
import megalib
x = megalib.login('user@example.com', '''password''', tfa=123456, prod=False)
```

### Megaport API documentation

[Login with user details](https://dev.megaport.com/#security-login-with-user-details)