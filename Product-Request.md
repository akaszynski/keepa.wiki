Product request for ASIN: 0134093410

Demonstrates accessing history of a product along with additional price types by using ``offers=True``

```python
import keepa

mykey = '###########'  # replace with actual key from https://keepa.com/#!api
api = keepa.Keepa(mykey)

# send request with offers=True for additional price history
products = api.query('0134093410', offers=True)
# see help(api.query) for more details

# access one product
product = products[0]

# access the new FBA history
times = product['data']['NEW_FBA_time']
prices = product['data']['NEW_FBA']

# see product['data'].keys() for all available keys

```