## login

Use the login function to authenticate user credentials and obtain a token. A Token is required for virtually every call.

### Usage
```python
import megalib
x = megalib.login(user, pasw, tfa, prod)
```

### Arguments
**user** (required) ```string``` Username

**pasw** (required) ```string``` Password

**tfa**```integer``` Two-Factor Authentication

**prod** ```boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
A successful login will return a tuple containing three objects. Object 0 contains the HTTP response status code. Object 1 contains all information created by the requests function. Object 2 contains the header which can be used for authenticating subsequent API calls.

```x[0]``` ```integer``` HTTPS response status code

```x[1]``` ```integer``` HTTPS response status code

```x[2]``` ```string``` Header containing token

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/login.py)
```python
import megalib
x = megalib.login(input('username'), input('password'), input('tfa'), False)
if x[0] == 200:
    print(x[0], x[1], x[2])
else:
    print(x[0], x[1])
```

**Output**

Success
```python
200 <Response [200]> {'X-Auth-Token': 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx', 'Content-Type': 'application/json'}
```

Error
```python
401 <Response [401]>
```



### Megaport API documentation

[Login with user details](https://dev.megaport.com/#security-login-with-user-details)