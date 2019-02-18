## login
Use the login function to authenticate user credentials and obtain a token. A Token is required for virtually every call.

### Usage
```python
import megalib
x = megalib.login(user, pasw, tfa, prod)
```

### Arguments
**user** (required) ```String``` Username

**pasw** (required) ```String``` Password

**tfa**```Integer``` Two-Factor Authentication

**prod** ```Boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
```x.status_code``` ```integer``` HTTPS Response Status Code

```x.json``` ```integer``` Response

```x.header``` ```string``` Header containing the Token

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/login.py)
```python
# Import megalib
import megalib

# Authenticate user credentials using the megalib.login function
auth = megalib.login(input('username: '), input('password: '), input('tfa (leave black if not enabled): '), prod=False)

# Check if logging was successful by observing the HTTP Status Code
if auth.status_code == 200:
    print('login successful')

    # Print HTTP Status Code, Response Body & Header
    print(str(auth.status_code), '\n' + str(auth.json) + '\n' + str(auth.header))

# Advise user if login failed
else:
    print('login failed')
```

### Megaport API documentation

[Login with user details](https://dev.megaport.com/#security-login-with-user-details)