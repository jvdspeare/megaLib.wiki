## mcr
Place or validate an order for an MCR (Megaport Cloud Router).

### Usage
```python
import megalib
x = megalib.mcr(header, loc_id, name, speed, market, asn, term, validate, prod)
```

### Arguments
**header** (required) ```String``` Header

**loc_id** (required) ```Integer``` Location ID

**name** (required) ```String``` Service Name

**market** (required) ```String``` Billing Market

**asn** ```integer``` ASN (Autonomous System Number)

**term** ```integer``` Contract Term in Months (1, 12, 24, 36)

**validate** ```boolean``` True = Validate, False = Order

**prod** ```boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
```x.status_code``` ```Integer``` HTTPS Response Status Code

```x.json``` ```Integer``` Response

```x.currency``` ```String``` Currency

```x.monthly_rate``` ```Integer``` Monthly Cost

```x.uid``` ```String``` TechnicalServiceUid

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/port.py)
```python
# Import megalib
import megalib

# Authenticate user credentials using the megalib.login function
auth = megalib.login(input('username: '), input('password: '), input('tfa (leave black if not enabled): '), prod=False)

# Check if logging was successful by observing the HTTP Status Code
if auth.status_code == 200:
    print('login successful')

    # Order port using the megalib.port function
    mcr = megalib.mcr(auth.header, input('location id: '), input('service name: '), input('speed: '),
                      input('market: '), input('asn: '), input('contract term: '), validate=False, prod=True)

    # Advise user if mcr order was successful
    if mcr.status_code == 200:
        print('port ordered successfully')

    # Advise user if mcr order failed
    else:
        print('port order failed')

# Advise user if login failed
else:
    print('login failed')
```

### Megaport API documentation
[Validate MCR Order](https://dev.megaport.com/#standard-api-orders-validate-mcr-order)

[Buy MCR](https://dev.megaport.com/#standard-api-orders-buy-mcr)