## List All Trips
[List All Trips reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-all-trips).

This function will return a list of all trips.
```python
# Retrieve all trips without pagination
users = travelperk.trips().trips().query().get()

#Retrieve a trips paginated response
users = travelperk.trips().trips().query().set_offset(50).set_limit(10).get()
```
## List All Bookings
[List All Bookings reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-all-bookings).

This function will return a list of all bookings.
```python
# Retrieve all bookings without pagination
users = travelperk.trips().bookings().query().get()

#Retrieve a bookings paginated response
users = travelperk.trips().bookings().query().set_offset(50).set_limit(10).get()
```
