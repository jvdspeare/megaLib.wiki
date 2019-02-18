## locations
Returns a list of Megaport enabled Data Centre locations with details about each.

### Usage
```python
import megalib
x = megalib.locations(header, prod)
```

### Arguments
**header** (required) ```String``` Header

**prod** ```Boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
```x.status_code``` ```Integer``` HTTPS response status code

```x.json``` ```String``` Response

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/locations.py)
```python
# Import megalib
import megalib

# Authenticate user credentials using the megalib.login function
auth = megalib.login(input('username: '), input('password: '), input('tfa (leave black if not enabled): '), prod=True)

# Check if logging was successful by observing the HTTP Status Code
if auth.status_code == 200:
    print('login successful')

    # Retrieve locations using the megalib.locations function
    loc = megalib.locations(auth.header, prod=True)
    
    # Check if the locations call was successful by observing the HTTP Status Code
    if loc.status_code == 200:
        # Print the body of the response
        print(loc.json)

    # Advise user if the locations call failed
    else:
        print('failed')

# Advise user if login failed
else:
    print('login failed')
```

### Megaport API documentation
[Locations](https://dev.megaport.com/#lists-used-for-ordering-locations)