## partner
Returns a list of public partner Megaports with details about each.

### Usage
```python
import megalib
x = megalib.partner(header, prod)
```

### Arguments
**header** (required) ```String``` Header

**prod** ```Boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
```x.status_code``` ```Integer``` HTTPS Response Status Code

```x.json``` ```String``` Response

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/partner.py)
```python
# Import megalib
import megalib

# Authenticate user credentials using the megalib.login function
auth = megalib.login(input('username: '), input('password: '), input('tfa (leave black if not enabled): '), prod=True)

# Check if logging was successful by observing the HTTP Status Code
if auth.status_code == 200:
    print('login successful')

    # Retrieve partner ports using the megalib.partner function
    pports = megalib.partner(auth.header, prod=True)

    # Check if the partner ports call was successful by observing the HTTP Status Code
    if pports.status_code == 200:
        # Print the body of the response
        print(pports.json)

    # Advise user if the partner ports call failed
    else:
        print('failed')

# Advise user if login failed
else:
    print('login failed')
```

### Megaport API documentation
[Partner Megaports](https://dev.megaport.com/#lists-used-for-ordering-partner-megaports)