## azure_lookup
Lookup an Azure Express Route Key to retrieve details about it. Some of these details are required to provision a VXC using that key.

### Usage
```python
import megalib
x = megalib.azure_lookup(header, azure_key, prod)
```

### Arguments
**header** (required) ```string``` Header

**azure_key** (required) ```string``` Azure Express Route Key

**prod** ```boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
A successful call will return a tuple containing eight objects. Object 0 contains the HTTP response status code. Object 1 contains all the information returned by the requests function. Object 2 is the maximum bandwidth of the connection configured on the Azure side. Objects 3 and 5 indicate if a particular target is already in use for the primary and secondary targets respectively. Object 4 and 6 contain the Uid for the primary and secondary targets respectively. Object 7 is the B End VLAN required to place an order.

```x.status_code``` ```integer``` HTTPS response status code

```x.response``` ```integer``` Response

```x.max_speed``` ```integer``` Maximum Bandwidth

```x.primary_target``` ```string``` or ```integer``` Primary Target: In Use Indicator - ```null``` or A End VLAN ID

```x.primary_uid``` ```string``` Uid of the Primary Target

```x.secondary_target``` ```string``` or ```integer``` Secondary Target: In Use Indicator - ```null``` or A End VLAN ID

```x.secondary_uid``` ```string``` Uid of the Secondary Target

```x.b_end_vlan``` ```integer``` B End VLAN ID

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/azure_lookup.py)
```python
import megalib

l = megalib.login(input('username'), input('password'))

if l[0] == 200:
    a = megalib.azure_lookup(l[2], input('azure expressroute key'))

    if a[0] == 200:
        print('key is valid')
    else:
        print('key is invalid')

else:
    print('failed login')
```

**Output**

Success
```python
key is valid
```

Error
```python
key is invalid
failed login
```

### Megaport API documentation

[Azure Lookup](https://dev.megaport.com/#cloud-partner-api-orders-azure-step-1-lookup)