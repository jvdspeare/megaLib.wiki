## speed_change_price
Retrieve information regarding the impact of a speed change to the price of a service.

### Usage
```python
import megalib
x = megalib.speed_change_price(header, uid, year, month, new_speed, prod)
```

### Arguments
**header** (required) ```String``` Header

**uid** (required) ```String``` Target Service Uid

**year** (required) ```Integer``` Year (2019...)

**month** (required) ```Integer``` Month (1 = January, 2 = February...)

**new_speed** (required) ```Integer``` New Service Speed

**prod** ```Boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
```x.status_code``` ```Integer``` HTTPS Response Status Code

```x.json``` ```Integer``` Response

```x.currency``` ```String``` Currency

```x.monthly_rate``` ```Integer``` Monthly Cost

```x.delta``` ```Integer``` Difference between the existing and new price

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/speed_change_price.py)
```python
# Import megalib
import megalib

# Authenticate user credentials using the megalib.login function
auth = megalib.login(input('username: '), input('password: '), input('tfa (leave black if not enabled): '), prod=True)

# Check if logging was successful by observing the HTTP Status Code
if auth.status_code == 200:
    print('login successful')

    # Retrieve speed change price using the megalib.speed_change_price function
    price = megalib.speed_change_price(auth.header, input('uid: '), input('year: '), input('month: '),
                                       input('new_speed: '), prod=True)

    # Print monthly cost
    if price.status_code == 200:
        print(price.currency + ' ' + str(price.new_monthly_rate))
        print('the difference in cost is: ' + str(price.delta))

    # Advise user if lookup failed
    else:
        print('price lookup failed')

# Advise user if login failed
else:
    print('login failed')
```

### Megaport API documentation
[Speed Change Price](https://dev.megaport.com/#price-speed-change-check-price)