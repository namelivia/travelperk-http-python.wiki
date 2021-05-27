## Service provider configuration
[Service provider configuration reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#service-provider-configuration).

This function will return TravelPerk's configuration details for our SCIM API, including which operations are supported.
```python
config = travelperk.scim().discovery().service_provider_config()
```

## List resource types
[List resource types reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-resource-types).

This function will return all available resources types for TravelPerk's SCIM API.
```python
types = travelperk.scim().discovery().resource_types()
```

## List all schemas
[List all schemas reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-all-schemas).

This function will return all schemas and their attributes.
```python
schemas = travelperk.scim().discovery().schemas()
```

## User schema details
[User schema details reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#retrieve-a-user).

This function will list all attributes for the User schema.
```python
schema = travelperk.scim().discovery().user_schema()
```

## Enterprise user schema details
[Enterprise user schema details reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#retrieve-an-enterprise-user).

This function will list all attributes for the User schema.
```python
schema = travelperk.scim().discovery().enterprise_user_schema()
```
