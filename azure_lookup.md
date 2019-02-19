## azure_lookup
Lookup an Azure Express Route Key to retrieve details about it. Some of these details are required to provision a VXC using that key.

### Usage
```python
import megalib
x = megalib.azure_lookup(header, azure_key, prod)
```

### Arguments
**header** (required) ```String``` Header

**azure_key** (required) ```String``` Azure Express Route Key

**prod** ```Boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
```x.status_code``` ```Integer``` HTTPS response status code

```x.response``` ```Integer``` Response

```x.max_speed``` ```Integer``` Maximum Bandwidth

```x.primary_target``` ```String``` or ```Integer``` Primary Target: In Use Indicator - ```null``` or A End VLAN ID

```x.primary_uid``` ```String``` Uid of the Primary Target

```x.secondary_target``` ```String``` or ```Integer``` Secondary Target: In Use Indicator - ```null``` or A End VLAN ID

```x.secondary_uid``` ```String``` Uid of the Secondary Target

```x.b_end_vlan``` ```Integer``` B End VLAN ID

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/azure_lookup.py)
```python
# Import megalib
import megalib

# Authenticate user credentials using the megalib.login function
auth = megalib.login(input('username: '), input('password: '), input('tfa (leave black if not enabled): '), prod=True)

# Check if logging was successful by observing the HTTP Status Code
if auth.status_code == 200:
    print('login successful')

    # lookup azure service key using the megalib.azure_lookup
    key = megalib.azure_lookup(auth.header, input('azure expressroute key: '), prod=True)

    # Print response if call successful
    if key.status_code == 200:
        print(key.json)

    # Advise user if lookup failed
    else:
        print('azure expressroute key lookup failed')

# Advise user if login failed
else:
    print('login failed')
```

### Megaport API documentation
[Azure Lookup](https://dev.megaport.com/#cloud-partner-api-orders-azure-step-1-lookup)