## Get flight emissions
[Get flight emissions endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/docs/emissions-api-sandbox#get-emissions-for-flight).

This function will return the carbon emissions for a flight.
```python
travelperk.greenperk().greenperk().flight_ermissions(
  'ES',
  'FR',
  'economy',
  'LHR',
)
```

## Get train emissions
[Get train emissions endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/docs/emissions-api-sandbox#get-emissions-for-train).

This function will return the carbon emissions for a train.
```python
travelperk.greenperk().greenperk().train_ermissions(
  'c44ba069-4109-4b40-815c-bf519c2c2844',
  '637d125e-9d00-478a-822c-e60c6e219227',
  'eurostar'
)
```

## Get car emissions
[Get car emissions endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/docs/emissions-api-sandbox#get-emissions-for-car).

This function will return the carbon emissions for a car.
```python
travelperk.greenperk().greenperk().car_ermissions('MCFD', 2, 100)
```

## Get hotel emissions
[Get hotel emissions endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/docs/emissions-api-sandbox#get-emissions-for-hotel).

This function will return the carbon emissions for a hotel.
```python
travelperk.greenperk().greenperk().hotel_ermissions('ES', 2)
```