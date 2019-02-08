## ix
Place or validate an order for an ix service.

### Usage
```python
import megalib
x = megalib.ix(header, uid, name, ix_name, asn, mac, speed, vlan, validate, prod)
```

### Arguments
**header** (required) ```string``` Header

**uid** (required) ```string``` Location ID

**name** (required) ```string``` Service Name

**ix_name** (required) ```string``` IX (Internet Exchange)

**asn** (required) ```integer``` ASN (Autonomous System Number)

**mac** (required) ```string``` MAC (Media Access Control) Address

**speed** (required) ```integer``` Rate Limit

**vlan** ```integer``` VLAN (Virtual Local Area Network)

**validate** ```boolean``` True = Validate, False = Order

**prod** ```boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
A successful call will return a tuple containing three objects. Object 0 contains the HTTP response status code. Object 1 contains all information created by the requests function. If the validation argument is set to True, object 2 contains the monthly rate. If the validation argument is set to False (default), object 2 contains the technicalServiceUid (Uid - required for VXC orders and some other functions).

```x[0]``` ```integer``` HTTPS response status code

```x[1]``` ```integer``` Response

```x[2]``` ```string``` or ```integer``` technicalServiceUid or Monthly rate

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/ix.py)
```python
import megalib
y = megalib.login(input('username'), input('password'))
if y[0] == 200:
    x = megalib.port(y[2], 32, 'megaport name', 1000, 'AU', validate=True)
    if x[0] == 200:
        print('monthly cost ' + str(x[2]))
        z = megalib.port(y[2], 32, 'megaport name', 1000, 'AU')
        print('Uid' + z[2])
        if z[0] == 200:
            a = megalib.ix(y[2], z[2], 'ix name', 'ix name name', 123456, 'b5:b4:b3:b2:b1:b0', 1000, validate=True)
            if a[0] == 200:
                print('monthly cost ' + str(a[2]))
                b = megalib.ix(y[2], z[2], 'ix name', 'ix name name', 123456, 'b5:b4:b3:b2:b1:b0', 1000)
                if b[0] == 200:
                    print('Uid' + b[2])
                else:
                    print('failed ix order')
            else:
                print('failed ix validation')
        else:
            print('failed port order')
    else:
        print('failed port validation')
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
failed ix order
failed ix validation
failed port order
failed port validation
failed login
```

### Megaport API documentation

[Validate IX Order](https://dev.megaport.com/#standard-api-orders-validate-ix-order)

[Buy IX](https://dev.megaport.com/#standard-api-orders-buy-ix)