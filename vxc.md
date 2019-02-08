## vxc
Place or validate an order for a VXC service.

### Usage
```python
import megalib
x = megalib.vxc(header, uid, b_uid, name, speed, vlan, b_vlan, validate, prod)
```

### Arguments
**header** (required) ```string``` Header

**uid** (required) ```string``` Location ID

**b_uid** (required) ```string``` B End Location ID

**name** (required) ```string``` Service Name

**speed** (required) ```integer``` Rate Limit

**vlan** ```integer``` VLAN (Virtual Local Area Network)

**b_vlan** ```integer``` B End VLAN (Virtual Local Area Network)

**validate** ```boolean``` True = Validate, False = Order

**prod** ```boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
A successful call will return a tuple containing three objects. Object 0 contains the HTTP response status code. Object 1 contains all information created by the requests function. If the validation argument is set to True, object 2 contains the monthly rate. If the validation argument is set to False (default), object 2 contains the technicalServiceUid (Uid - required for VXC orders and some other functions).

```x[0]``` ```integer``` HTTPS response status code

```x[1]``` ```integer``` Response

```x[2]``` ```string``` or ```integer``` vxcJTechnicalServiceUid or Monthly rate

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/vxc.py)
```python
import megalib
l = megalib.login(input('username'), input('password'))
a = megalib.port(l[2], 44, 'megaport 44', 1000, 'AU')
b = megalib.port(l[2], 144, 'megaport 144', 1000, 'AU')
v = megalib.vxc(l[2], a[2], b[2], 'vxc', 1000)
```

**Output**

Success
```python

```

### Megaport API documentation

[Validate VXC Order](https://dev.megaport.com/#standard-api-orders-validate-vxc-order)

[Buy VXC](https://dev.megaport.com/#standard-api-orders-buy-vxc)