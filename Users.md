## List users
[List users endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-all-users).

This function will list all users.
```python
#Get all users without pagination
users = travelperk.scim().users().query().get()

#Get paginated users
users = travelperk.scim().users().query().set_count(
    3
).set_start_index(
    3
).get()
```

## Create a new user
[Create a new user reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#create-a-new-user).

A user can be created using the create method, setting the minimum required parameters like this:

```python
newUser = travelperk.scim().users().create(
  'username',
  True, # Create an active user
  'Given name',
  'Family name'
)
```

Or for more complex user creation the `make` method can be used for creating a new user request, setting all available attributes an finally calling the `save` method for sending the new user to TravelPerk like:

```python
newUser = travelperk.scim().users().make(
  'username',
  True, # Create an active user
  'Given name',
  'Family name'
).set_locale('en')
 .set_title('manager')
 .save()
```

## Retrieve a user
[Retrieve a user endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#retrieve-a-user-1).

Given a user id this function will return all user fields.
```python
user_id = 1
user = travelperk.scim().users().get(user_id)
```

## Update a user
[Update a user endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#update-a-user).

This operation [has not been implemented yet](https://github.com/namelivia/travelperk-http-python/issues/7) you can use Replace a user instead.

## Replace a user
[Replace a user endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#replace-a-user).

Given a user id and a set of attributes this will override all of a user's attributes.
```python
user_id = 1
replaced_user = travelperk.scim().users().modify(
  user_id,
  'username',
  True, # Active user
  'Given name',
  'Family name'
).set_locale('fr').save()
```

## Delete a user
[Delete a user endpoint reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#deactivate-a-user).

Given a user id this function will remove it.
```python
user_id = 1
travelperk.scim().users().delete(user_id)
```

## Get genders

Will return all possible genders.
```python
travelperk.scim().users().genders()
```

## Get languages

Will return all possible languages.
```python
travelperk.scim().users().languages()
```
