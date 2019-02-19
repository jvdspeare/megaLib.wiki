## vxc
Place or validate an order for a VXC service.

### Usage
```python
import megalib
x = megalib.vxc(header, uid, b_uid, name, speed, vlan, b_vlan, validate, prod)
```

### Arguments
**header** (required) ```String``` Header

**uid** (required) ```String``` Service UID

**b_uid** (required) ```String``` B End Service UID

**name** (required) ```String``` Service Name

**speed** (required) ```Integer``` Rate Limit

**vlan** ```Integer``` VLAN (Virtual Local Area Network)

**b_vlan** ```Integer``` B End VLAN (Virtual Local Area Network)

**validate** ```Boolean``` True = Validate, False = Order

**prod** ```Boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
```x.status_code``` ```Integer``` HTTPS Response Status Code

```x.json``` ```Integer``` Response

```x.currency``` ```String``` Currency

```x.monthly_rate``` ```Integer``` Monthly Cost

```x.uid``` ```String``` vxcJTechnicalServiceUid

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/vxc.py)
```python
# Import megalib
import megalib

# Authenticate user credentials using the megalib.login function
auth = megalib.login(input('username: '), input('password: '), input('tfa (leave black if not enabled): '), prod=False)

# Check if logging was successful by observing the HTTP Status Code
if auth.status_code == 200:
    print('login successful')

    # Order vxc using the megalib.vxc function
    vxc = megalib.vxc(auth.header, input('a end port uid: '), input('b end port uid: '), input('name: '), 
                      input('speed: '), input('a end vlan: '), input('b end vlan'), validate=False, prod=True)

    # Advise user if vxc order was successful
    if vxc.status_code == 200:
        print('vxc ordered successfully')

    # Advise user if vxc order failed
    else:
        print('vxc order failed')

# Advise user if login failed
else:
    print('login failed')
```

### Megaport API documentation
[Validate VXC Order](https://dev.megaport.com/#standard-api-orders-validate-vxc-order)

[Buy VXC](https://dev.megaport.com/#standard-api-orders-buy-vxc)