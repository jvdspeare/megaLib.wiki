## aws
Place or validate an order for a VXC service to Amazon Web Services (AWS).

### Usage
```python
import megalib
x = megalib.aws(header, uid, b_uid, name, speed, asn, account_num, vlan, peering_type, auth_key, cidr, cust_ip, aws_ip, validate, prod)
```

### Arguments
**header** (required) ```string``` Header

**uid** (required) ```string``` Service UID

**b_uid** (required) ```string``` B End Service UID (target AWS Megaport)

**name** (required) ```string``` Service Name

**speed** (required) ```integer``` Rate Limit

**asn** (required) ```integer``` ASN (Autonomous System Number)

**account_num** (required) ```string``` Target AWS Account Number

**vlan** ```integer``` VLAN (Virtual Local Area Network)

**peering_type** ```string``` AWS Peering Type (Private or Public)

**auth_key** ```string``` BGP MD5 Authentication Key

**cidr** ```string``` Advertised Prefixes

**cust_ip** ```string``` Customer BGP Peer IP Address

**aws_ip** ```string``` AWS BGP Peer IP Address

**validate** ```boolean``` True = Validate, False = Order

**prod** ```boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
A successful call will return a tuple containing three objects. Object 0 contains the HTTP response status code. Object 1 contains all information created by the requests function. If the validation argument is set to True, object 2 contains the monthly rate. If the validation argument is set to False (default), object 2 contains the vxcJTechnicalServiceUid.

```x[0]``` ```integer``` HTTPS response status code

```x[1]``` ```integer``` Response

```x[2]``` ```string``` or ```integer``` vxcJTechnicalServiceUid or Monthly rate

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/aws.py)
```python
import megalib
a = list()

l = megalib.login(input('username'), input('password'))

if l[0] == 200:

    y = megalib.port(l[2], 44, 'megaport', 1000, 'AU')

    if y[0] == 200:
        print('megaport deployed successfully')
        v = megalib.aws(l[2], y[2], 'df37ac05-0c21-4292-9729-695f5ea4645d', 'aws vxc', 1000, 123456, '684021030471')

        if v[0] == 200:
            print('vxc deployed successfully')
        else:
            print('error, here is what megaport says...' + v[1], v[1].json())

    else:
        print('failed to deploy megaport')

else:
    print('failed login')
```

**Output**

Success
```python
megaport deployed successfully
vxc deployed successfully
```

Error
```python
failed login
failed to deploy megaport
error, here is what megaport says...
```

### Megaport API documentation

[Validate VXC Order to AWS](https://dev.megaport.com/#cloud-partner-api-orders-validate-vxc-to-cloud-partner)

[Buy VXC to AWS](https://dev.megaport.com/#cloud-partner-api-orders-aws-buy)