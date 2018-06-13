Product request for ASIN: 0134093410

Demonstrates accessing history of a product along with additional price types by using ``offers=True``

```python
import keepaAPI

mykey = '###########'  # replace with actual key from https://keepa.com/#!api
api = keepaAPI.API(mykey)

# send request with offers=True for additional price history
products = api.ProductQuery('0134093410', offers=True)
# see help(api.ProductQuery) for more details

# access one product
product = products[0]

# access the new FBA history
times = product['data']['NEW_FBA']
prices = product['data']['NEW_FBA']

# see product['data'].keys() for all available keys

```