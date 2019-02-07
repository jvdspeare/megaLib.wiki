## ix_locations
Returns a list of available IX locations from a specific Data Centre location with details about each.

### Usage
```python
import megalib
x = megalib.ix_locations(header, loc_id, prod)
```

### Arguments
**header** (required) ```string``` Header

**loc_id** (required) ```integer``` Location ID

**prod** ```boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
A successful login will return a tuple containing two objects. Object 0 contains the HTTP response status code. Object 1 contains all information created by the requests function.

```x[0]``` ```integer``` HTTPS response status code

```x[1]``` ```integer``` Response

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/ix_locations.py)
```python
import megalib
y = megalib.login(input('username'), input('password'))
if y[0] == 200:
    x = megalib.ix_locations(y[2], 29)
    print(x[1].json())
else:
    print('failed login')
```

**Output**

Success
```python
{'message': 'Available IX types for location 29', 'terms': 'This data is subject to the Acceptable Use Policy https://www.megaport.com/legal/acceptable-use-policy', 'data': ...
```

Error
```python
failed login
```

### Megaport API documentation

[Internet Exchanges IX](https://dev.megaport.com/#lists-used-for-ordering-internet-exchanges-ix)