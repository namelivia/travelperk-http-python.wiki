## List all invoice profiles
[List all invoice profiles reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-invoice-profiles).

This function will return a list of all invoice profiles.
```python
# Retrieve all invoice proflies without pagination
invoices = travelperk.expenses().invoice_profiles().query().get()

#Retrieve an invoices paginated response
invoices = travelperk.expenses().invoice_profiles().query().set_offset(
    20
).set_limit(
    30
).get()
```
