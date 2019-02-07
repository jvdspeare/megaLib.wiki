## partner

Returns a list of public partner Megaports with details about each.
### Usage
```python
import megalib
x = megalib.partner(header, prod)
```

### Arguments
**header** (required) ```string``` Header

**prod** ```boolean``` Environment, True = https://api.megaport.com, False = https://api-staging.megaport.com

### Response
A successful login will return a tuple containing two objects. Object 0 contains the HTTP response status code. Object 1 contains all information created by the requests function.

```x[0]``` ```integer``` HTTPS response status code

```x[1]``` ```integer``` Response

### Example
[source](https://github.com/jvdspeare/megaLib/blob/master/examples/partner.py)
```python
import megalib
y = megalib.login(input('username'), input('password'))
if y[0] == 200:
    x = megalib.partner(y[2])
    print(x[1].json())
else:
    print('failed login')
```

**Output**

Success
```python
{'message': 'All Partner Megaports', 'terms': 'This data is subject to the Acceptable Use Policy https://www.megaport.com/legal/acceptable-use-policy', 'data': ...
```

Error
```python
failed login
```

### Megaport API documentation

[Partner Megaports](https://dev.megaport.com/#lists-used-for-ordering-partner-megaports)