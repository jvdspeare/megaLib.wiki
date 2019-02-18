## change_pasw
Changes a users password.

### Usage
```python
import megalib
x = megalib.change_pasw(header, old_pasw, new_pasw, prod)
```

### Arguments
**header** (required) ```String``` Header

**old_pasw** (required) ```String``` Old Password

**new_pasw** (required) ```String``` New Password

**prod** ```Boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
```x.status_code``` ```Integer``` HTTPS Response Status Code

```x.json``` ```String``` Response

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/change_pasw.py)
```python
# Import megalib
import megalib

# Authenticate user credentials using the megalib.login function
auth = megalib.login(input('username: '), input('password: '), input('tfa (leave black if not enabled): '), prod=True)

# Check if logging was successful by observing the HTTP Status Code
if auth.status_code == 200:
    print('login successful')

    # Change user password using the megalib.change_pasw function
    passw = megalib.change_pasw(auth.header, 'old password: ', 'new password: ', prod=True)

    # Check if password change was successful by observing the HTTP Status Code
    if passw.status_code == 200:
        print('password changed')

    # Advise user if password change failed
    else:
        print('password change failed')

# Advise user if login failed
else:
    print('login failed')
```

### Megaport API documentation
[Change password](https://dev.megaport.com/#security-change-password)