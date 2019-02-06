## change_pasw

Changes a users password.

### Usage
```python
import megalib
x = megalib.change_pasw(header, old_pasw, new_pasw, prod)
```

### Arguments
**header** (required) ```string``` Header

**old_pasw** (required) ```string``` Old Password

**new_pasw** (required) ```string``` New Password

**prod** ```boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
A successful login will return a tuple containing two objects. Object 0 contains the HTTP response status code. Object 1 contains all information created by the requests function.

```x[0]``` ```integer``` HTTPS response status code

```x[1]``` ```integer``` Response

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/change_pasw.py)
```python
import megalib
y = megalib.login_token(input('username'), input('password'))
if y[0] == 200:
    x = megalib.change_pasw(y[2], input('old password'), input('new password'))
else:
    print('failed login')
```

**Output**

Success
```python
200 <Response [200]>
```

Error
```python
400 <Response [400]>
```



### Megaport API documentation

[Change password](https://dev.megaport.com/#security-change-password)