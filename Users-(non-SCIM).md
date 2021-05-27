## List All Users
[List All Users reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-all-users-1).

This function will return a list of all users.
```python
# Retrieve all users without pagination
users = travelperk.users().users().query().get()

#Retrieve a users paginated response
users = travelperk.users().users().query().set_offset(50).set_limit(10).get()
```
