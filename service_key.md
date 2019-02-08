## service_key
Create a service key for a specific Megaport.

### Usage
```python
import megalib
x = megalib.service_key(header, uid, desc, vlan, single_use, max_speed, pre_approved, active, s_time, e_time,  prod)
```

### Arguments
**header** (required) ```string``` Header

**uid** (required) ```string``` Service UID

**desc** (required) ```string``` Description

**vlan** ```integer``` VLAN (Virtual Local Area Network) ID

**single_use** ```string``` (functions as a boolean) ```'true'``` or ```'false'``` are the only valid values

**max_speed** ```integer``` Max Speed in Mbps

**pre_approved** ```string``` (functions as a boolean) ```'true'``` or ```'false'``` are the only valid values

**active** ```string``` (functions as a boolean) ```'true'``` or ```'false'``` are the only valid values

**s_time** ```integer``` Time at which the key becomes valid (in epoch time)

**e_time** ```integer``` Time at which the key becomes invalid (in epoch time)

**prod** ```boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
A successful call will return a tuple containing two objects. Object 0 contains the HTTP response status code. Object 1 contains all the information returned by the requests function.

```x[0]``` ```integer``` HTTPS response status code

```x[1]``` ```integer``` Response

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/service_key.py)
```python
import megalib
x = megalib.login(input('username'), input('password'))

if x[0] == 200:
    y = megalib.service_key(x[2], 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx', 'test service key')
    print(y[1].json())
else:
    print('failed login')
```

**Output**

Success
```python
```

Error
```python
failed login
```

### Megaport API documentation

[Generate Service Key](https://dev.megaport.com/#standard-api-orders-service-keys-post)