## logout

Logout using an existing Token.

### Usage
```python
import megalib
x = megalib.logout(token, prod)
```

### Arguments
**token** (required) ```string``` Token

**prod** ```boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
A successful logout will return a tuple containing two objects. Object 0 contains the HTTP response status code. Object 1 contains all information created by the requests function.

```x[0]``` ```integer``` HTTPS response status code

```x[1]``` ```integer``` Response

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/logout.py)
```python
import megalib
x = megalib.logout(input('token'), False)
print(x[0], x[1])
```

**Output**

Success
```python
200 <Response [200]>
```

Error
```python
405 <Response [405]>
```

### Megaport API documentation

[Logout](https://dev.megaport.com/#security-logout)