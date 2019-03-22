## lifecycle_change_price
Retrieve information regarding the impact of a lifecycle change (termination) to the price of a service.

### Usage
```python
import megalib
x = megalib.ifecycle_change_price(header, uid, action, prod)
```

### Arguments
**header** (required) ```String``` Header

**uid** (required) ```String``` Target Service Uid

**action** (required) ```String``` Lifecycle action (CANCEL or TERMINATE)

**prod** ```Boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
```x.status_code``` ```Integer``` HTTPS Response Status Code

```x.json``` ```Integer``` Response

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/speed_change_price.py)
```python
# Import megalib
import megalib

# Authenticate user credentials using the megalib.login function
auth = megalib.login(input('username: '), input('password: '), input('tfa (leave black if not enabled): '), prod=True)

# Check if logging was successful by observing the HTTP Status Code
if auth.status_code == 200:
    print('login successful')

    # Retrieve speed change price using the megalib.speed_change_price function
    price = megalib.lifecycle_change_price(auth.header, input('uid: '), input('action: '), input('month: '), prod=True)

    # Print json
    if price.status_code == 200:

    # Advise user if lookup failed
    else:
        print('price lookup failed')

# Advise user if login failed
else:
    print('login failed')
```

### Megaport API documentation
[Lifecycle Action Change Price Check](https://dev.megaport.com/#price-lifecycle-action-change-price-check)