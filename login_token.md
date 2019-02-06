## login_token

Authenticate an existing Token; a Token is required for virtually every call.

### Usage
```python
import megalib
x = megalib.login_token(token, prod)
```

### Arguments
**token** (required) ```string``` Token

**prod** ```boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
A successful login will return a tuple containing two objects. Object 0 contains the HTTP response status code. Object 1 contains all information created by the requests function.

```x[0]``` ```integer``` HTTPS response status code

```x[1]``` ```integer``` HTTPS response status code

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/login_token.py)
```python
import megalib
x = megalib.login_token(input('token'), False)
print(x[0], x[1])
```

**Output**

Success
```python
200 <Response [200]>
```

Error
```python
401 <Response [401]>
```

### Megaport API documentation

[Login with token](https://dev.megaport.com/#security-login-with-token)