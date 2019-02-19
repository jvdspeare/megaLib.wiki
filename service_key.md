## service_key
Create a service key for a specific Megaport.

### Usage
```python
import megalib
x = megalib.service_key(header, uid, desc, vlan, single_use, max_speed, pre_approved, active, s_time, e_time,  prod)
```

### Arguments
**header** (required) ```String``` Header

**uid** (required) ```String``` Service UID

**desc** (required) ```String``` Description

**vlan** ```Integer``` VLAN (Virtual Local Area Network) ID

**single_use** ```String``` (functions as a boolean) ```'true'``` or ```'false'``` are the only valid values

**max_speed** ```Integer``` Max Speed in Mbps

**pre_approved** ```String``` (functions as a boolean) ```'true'``` or ```'false'``` are the only valid values

**active** ```String``` (functions as a boolean) ```'true'``` or ```'false'``` are the only valid values

**s_time** ```Integer``` Time at which the key becomes valid (in epoch time)

**e_time** ```Integer``` Time at which the key becomes invalid (in epoch time)

**prod** ```Boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
```x.status_code``` ```Integer``` HTTPS Response Status Code

```x.json``` ```String``` Response

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/service_key.py)
```python
# Import megalib
import megalib

# Authenticate user credentials using the megalib.login function
auth = megalib.login(input('username: '), input('password: '), input('tfa (leave black if not enabled): '), prod=True)

# Check if logging was successful by observing the HTTP Status Code
if auth.status_code == 200:
    print('login successful')

    # Create a service keys for a particular port using the megalib.service_key
    key = megalib.service_key(auth.header, input('port uid: '), input('description: '), input('vlan: '),
                              input('single use: '), input('max speed: '), input('pre-approved: '), input('active: '),
                              input('start time: '), input('end time: '), prod=True)

    # Advise user if call successful
    if key.status_code == 200:
        print('key created successfully')

    # Advise user if call failed
    else:
        print('failed to create service key')

# Advise user if login failed
else:
    print('login failed')
```

### Megaport API documentation
[Generate Service Key](https://dev.megaport.com/#standard-api-orders-service-keys-post)