## service_key_lookup
Lookup existing service keys for a specific Megaport.

### Usage
```python
import megalib
x = megalib.service_key_lookup(header, uid, prod)
```

### Arguments
**header** (required) ```string``` Header

**uid** (required) ```string``` Service UID

**prod** ```boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
A successful call will return a tuple containing two objects. Object 0 contains the HTTP response status code. Object 1 contains all the information returned by the requests function.

```x[0]``` ```integer``` HTTPS response status code

```x[1]``` ```integer``` Response

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/service_key_lookup.py)
```python
import megalib
x = megalib.login(input('username'), input('password'))

if x[2] == 200:
    y = megalib.service_key_lookup(x[2], 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx')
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

[Service Keys](https://dev.megaport.com/#standard-api-orders-service-keys-get)