## login_token

Use the login_token function to verify a token is valid.

### Usage
```python
import megalib
x = megalib.login_token(token, prod)
```

### Arguments
```
token = string | token
prod = boolean | environment | true = https://api.megaport.com, false = https://api-staging.megaport.com
```

### Response
When a valid token is used the status code will be 200. If the token is invalid the status code will be 401.

### Example
```python
import megalib
x = login_token('xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx', False)
print(x.status_code)
```

Output

```python
200
```

### Megaport API documentation

[Login with user details](https://dev.megaport.com/#security-login-with-token)