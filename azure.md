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
# Import megalib
import megalib

# Authenticate user credentials using the megalib.login function
auth = megalib.login(input('username: '), input('password: '), input('tfa (leave black if not enabled): '), prod=False)

# Check if logging was successful by observing the HTTP Status Code
if auth.status_code == 200:
    print('login successful')

    # Order VXC to Azure using the megalib.azure function
    azure = megalib.azure(auth.header, input('uid: '), input('azure target uid: '), input('name: '), input('speed: '),
                          input('azure end vlan: '), input('azure expressroute key: '), input('private peering: '),
                          input('microsoft peering: '), input('a end vlan: '), validate=False, prod=True)

    # Advise user if order was successful
    if azure.status_code == 200:
        print('azure vxc ordered successfully')

    # Advise user if order failed
    else:
        print('azure vxc order failed')

# Advise user if login failed
else:
    print('login failed')
```

### Megaport API documentation
[Validate VXC Order to Azure](https://dev.megaport.com/#cloud-partner-api-orders-validate-vxc-to-cloud-partner)

[Buy VXC to Azure](https://dev.megaport.com/#cloud-partner-api-orders-azure-step-2-buy)