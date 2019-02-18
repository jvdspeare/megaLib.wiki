## logout
Logout using an existing Token.

### Usage
```python
import megalib
x = megalib.logout(token, prod)
```

### Arguments
**token** (required) ```String``` Token

**prod** ```Boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
```x.status_code``` ```Integer``` HTTPS Response Status Code

```x.json``` ```String``` Response

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/logout.py)
```python
# Import megalib
import megalib

# logout an existing token using the megalib.logout function
auth = megalib.logout(input('token: '), prod=False)

# Check if logout was successful by observing the HTTP Status Code
if auth.status_code == 200:
    print('logout successful')

# Advise user if logout failed
else:
    print('logout failed')
```

### Megaport API documentation
[Logout](https://dev.megaport.com/#security-logout)