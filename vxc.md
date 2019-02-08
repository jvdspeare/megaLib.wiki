## vxc
Place or validate an order for a VXC service.

### Usage
```python
import megalib
x = megalib.vxc(header, uid, b_uid, name, speed, vlan, b_vlan, validate, prod)
```

### Arguments
**header** (required) ```string``` Header

**uid** (required) ```string``` Service UID

**b_uid** (required) ```string``` B End Service UID

**name** (required) ```string``` Service Name

**speed** (required) ```integer``` Rate Limit

**vlan** ```integer``` VLAN (Virtual Local Area Network)

**b_vlan** ```integer``` B End VLAN (Virtual Local Area Network)

**validate** ```boolean``` True = Validate, False = Order

**prod** ```boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
A successful call will return a tuple containing three objects. Object 0 contains the HTTP response status code. Object 1 contains all information created by the requests function. If the validation argument is set to True, object 2 contains the monthly rate. If the validation argument is set to False (default), object 2 contains the vxcJTechnicalServiceUid.

```x[0]``` ```integer``` HTTPS response status code

```x[1]``` ```integer``` Response

```x[2]``` ```string``` or ```integer``` vxcJTechnicalServiceUid or Monthly rate

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/vxc.py)
```python
import megalib
a = list()

l = megalib.login(input('username'), input('password'))

if l[0] == 200:

    for x in (44, 144):
        y = megalib.port(l[2], x, 'megaport ' + str(x), 1000, 'AU')
        if y[0] == 200:
            a.append(y[2])
            print('megaport ' +str(x) + ' deployed successfully')
        else:
            quit(print('failed to deploy megaport ' + str(x)))
    
    v = megalib.vxc(l[2], a[0], a[1], 'vxc', 1000)
    if v[0] == 200:
        print('vxc deployed successfully')
        
else:
    print('failed login')
```

**Output**

Success
```python
megaport 44 deployed successfully
megaport 144 deployed successfully
vxc deployed successfully
```

Error
```python
failed login
failed to deploy megaport 44
failed to deploy megaport 144
```

### Megaport API documentation

[Validate VXC Order](https://dev.megaport.com/#standard-api-orders-validate-vxc-order)

[Buy VXC](https://dev.megaport.com/#standard-api-orders-buy-vxc)