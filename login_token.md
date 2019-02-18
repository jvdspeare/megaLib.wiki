## login_token
Authenticate an existing Token. A Token is required for virtually every call.

### Usage
```python
import megalib
x = megalib.login_token(token, prod)
```

### Arguments
**token** (required) ```String``` Token

**prod** ```Boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
```x.status_code``` ```Integer``` HTTPS Response Status Code

```x.json``` ```Integer``` Response

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/login_token.py)
```python
# Import megalib
import megalib

# Authenticate user token using the megalib.login_token function
auth = megalib.login_token(input('token: '), prod=True)

# Check if authentication was successful by observing the HTTP Status Code
if auth.status_code == 200:
    print('Token valid')

# Advise user if authentication failed
else:
    print('Authentication failed')
```

### Megaport API documentation
[Login with token](https://dev.megaport.com/#security-login-with-token)