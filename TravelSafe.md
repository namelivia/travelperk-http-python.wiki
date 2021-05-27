## Get travel restrictions
[Get travel restrictions endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#retrieve-a-travel-restriction).

Given the origin, destination, and a `Carbon` date, this function will fetch the travel restrictions between the two locations at the specific date.
```python
travelperk.travel_safe().travel_safe().travel_restrictions(
  'ES',
  'FR',
  'country_code',
  'country_code',
  datetime.date.today()
)
```

## Get local summary
[Get local summary endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#retrieve-a-local-guideline).

Given the location this function will fetch the local guidelines summary for that location.
```python
travelperk.travel_safe().travel_safe().local_summary('ES', 'country_code')
```

## Get airline safety measures
[Get airline safety measures endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#retrieve-airline-safety-measures).

Given the iata code for the airline this function will fetch the safety measures for that airline.
```python
webhook = travelperk.travel_safe().travel_safe().airline_safety_measures('LH')
```


## Get location types

Will return all possible location types.
```python
travelperk.travel_safe().travel_safe().location_types()
```
