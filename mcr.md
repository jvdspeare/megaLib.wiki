## mcr
Place or validate an order for a MCR (Megaport Cloud Router).

### Usage
```python
import megalib
x = megalib.port(header, loc_id, name, speed, market, asn, term, validate, prod)
```

### Arguments
**header** (required) ```string``` Header

**loc_id** (required) ```integer``` Location ID

**name** (required) ```string``` Service Name

**market** (required) ```string``` Billing Market

**asn** ```integer``` ASN (Autonomous System Number)

**term** ```integer``` Contract Term in Months (1, 12, 24, 36)

**validate** ```boolean``` True = Validate, False = Order

**prod** ```boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
A successful call will return a tuple containing three objects. Object 0 contains the HTTP response status code. Object 1 contains all information created by the requests function. If the validation argument is set to True, object 2 contains the monthly rate. If the validation argument is set to False (default), object 2 contains the technicalServiceUid (Uid - required for VXC orders and some other functions).

```x[0]``` ```integer``` HTTPS response status code

```x[1]``` ```integer``` Response

```x[2]``` ```string``` or ```integer``` technicalServiceUid or Monthly rate

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/port.py)
```python
import megalib
y = megalib.login(input('username'), input('password'))
if y[0] == 200:
    x = megalib.port(y[2], 32, 'megaport name', 1000, 'AU', validate=True)
    if x[0] == 200:
        print('monthly cost ' + str(x[2]))
        z = megalib.port(y[2], 32, 'megaport name', 1000, 'AU')
        print('Uid' + z[2])
    else:
        print('failed validation')
else:
    print('failed login')
```

**Output**

Success
```python
monthly cost 400.0
Uidxxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

Error
```python
failed validation
failed login
```

### Megaport API documentation

[Validate MCR Order](https://dev.megaport.com/#standard-api-orders-validate-mcr-order)

[Buy MCR](https://dev.megaport.com/#standard-api-orders-buy-mcr)