## ix
Place or validate an order for an IX service.

### Usage
```python
import megalib
x = megalib.ix(header, uid, name, ix_name, asn, mac, speed, vlan, validate, prod)
```

### Arguments
**header** (required) ```String``` Header

**uid** (required) ```String``` Location ID

**name** (required) ```String``` Service Name

**ix_name** (required) ```String``` IX (Internet Exchange)

**asn** (required) ```Integer``` ASN (Autonomous System Number)

**mac** (required) ```String``` MAC (Media Access Control) Address

**speed** (required) ```Integer``` Rate Limit

**vlan** ```Integer``` VLAN (Virtual Local Area Network)

**validate** ```Boolean``` True = Validate, False = Order

**prod** ```Boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
```x.status_code``` ```Integer``` HTTPS Response Status Code

```x.json``` ```Integer``` Response

```x.currency``` ```String``` Currency

```x.monthly_rate``` ```Integer``` Monthly Cost

```x.uid``` ```String``` TechnicalServiceUid

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/ix.py)
```python
# Import megalib
import megalib

# Authenticate user credentials using the megalib.login function
auth = megalib.login(input('username: '), input('password: '), input('tfa (leave black if not enabled): '), prod=False)

# Check if logging was successful by observing the HTTP Status Code
if auth.status_code == 200:
    print('login successful')

    # Order is using the megalib.ix function
    ix = megalib.ix(auth.header, input('uid: '), input('service name: '), input('ix name: '),
                        input('asn: '), input('mac address: '), input('speed: '), input('vlan: '),
                    validate=False, prod=True)

    # Advise user if ix order was successful
    if ix.status_code == 200:
        print('ix ordered successfully')

    # Advise user if ix order failed
    else:
        print('ix order failed')

# Advise user if login failed
else:
    print('login failed')
```

### Megaport API documentation
[Validate IX Order](https://dev.megaport.com/#standard-api-orders-validate-ix-order)

[Buy IX](https://dev.megaport.com/#standard-api-orders-buy-ix)