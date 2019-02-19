## azure
Place or validate an order for a VXC service to Microsoft Azure.

### Usage
```python
import megalib
x = megalib.azure(header, uid, b_uid, name, speed, b_vlan, azure_key, private, microsoft, vlan, validate, prod)
```

### Arguments
**header** (required) ```String``` Header

**uid** (required) ```String``` Service UID

**b_uid** (required) ```String``` B End Service UID (Target Azure Megaport)

**name** (required) ```String``` Service Name

**speed** (required) ```Integer``` Rate Limit

**b_vlan** (required) ```Integer``` B End VLAN ID

**azure_key** (required) ```String``` Azure Express Route Key

**private** ```Boolean``` True = Private Peering Enabled, False = Private Peering Disabled

**microsoft** ```Boolean``` True = Microsoft Peering Enabled, False = Microsoft Peering Disabled

**vlan** ```Integer``` VLAN (Virtual Local Area Network) ID

**validate** ```Boolean``` True = Validate, False = Order

**prod** ```Boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
```x.status_code``` ```Integer``` HTTPS Response Status Code

```x.json``` ```Integer``` Response

```x.currency``` ```String``` Currency

```x.monthly_rate``` ```Integer``` Monthly Cost

```x.uid``` ```String``` vxcJTechnicalServiceUid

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

### Megaport API documentation
[Validate VXC Order to Azure](https://dev.megaport.com/#cloud-partner-api-orders-validate-vxc-to-cloud-partner)

[Buy VXC to Azure](https://dev.megaport.com/#cloud-partner-api-orders-azure-step-2-buy)