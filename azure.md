## azure
Place or validate an order for a VXC service to Amazon Web Services (AWS).

### Usage
```python
import megalib
x = megalib.azure(header, uid, b_uid, name, speed, b_vlan, azure_key, private, microsoft, vlan, validate, prod)
```

### Arguments
**header** (required) ```string``` Header

**uid** (required) ```string``` Service UID

**b_uid** (required) ```string``` B End Service UID (Target Azure Megaport)

**name** (required) ```string``` Service Name

**speed** (required) ```integer``` Rate Limit

**b_vlan** (required) ```integer``` B End VLAN ID

**azure_key** (required) ```string``` Azure Express Route Key

**private** ```boolean``` True = Private Peering Enabled, False = Private Peering Disabled

**microsoft** ```boolean``` True = Microsoft Peering Enabled, False = Microsoft Peering Disabled

**vlan** ```integer``` VLAN (Virtual Local Area Network) ID

**validate** ```boolean``` True = Validate, False = Order

**prod** ```boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
A successful call will return a tuple containing three objects. Object 0 contains the HTTP response status code. Object 1 contains all the information created by the requests function. If the validation argument is set to True, object 2 contains the monthly rate. If the validation argument is set to False (default), object 2 contains the vxcJTechnicalServiceUid.

```x[0]``` ```integer``` HTTPS response status code

```x[1]``` ```integer``` Response

```x[2]``` ```string``` or ```integer``` vxcJTechnicalServiceUid or Monthly rate

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/azure.py)
```python
import megalib
a = list()

l = megalib.login(input('username'), input('password'))

k = input('azure expressroute key')

if l[0] == 200:
    a = megalib.azure_lookup(l[2], k)

    if a[0] == 200:
        y = megalib.port(l[2], 44, 'megaport', 1000, 'AU')

        if y[0] == 200:
            print('megaport deployed successfully')
            v = megalib.azure(l[2], y[2], a[4], 'azure vxc', 1000, a[7], k)

            if v[0] == 200:
                print('vxc deployed successfully')
            else:
                print('error, here is what megaport says...' + v[1], v[1].json())

        else:
            print('failed to deploy megaport')

    else:
        print('failed azure expressroute key lookup')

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
failed azure expressroute key lookup
failed to deploy megaport
error, here is what megaport says...
```

### Megaport API documentation

[Validate VXC Order to Azure](https://dev.megaport.com/#cloud-partner-api-orders-validate-vxc-to-cloud-partner)

[Buy VXC to Azure](https://dev.megaport.com/#cloud-partner-api-orders-azure-step-2-buy)