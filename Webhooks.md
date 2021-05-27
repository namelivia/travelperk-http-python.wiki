## List all webhooks
[List all webhook endpoints reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#list-webhooks).

This function will list all webhook subscriptions.
```python
webhooks = travelperk.webhooks().webhooks().all()
```

## Create a webhook
[Create a webhook endpoints reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#subscribe-to-event).

Given the attributes for a new webhook, this function will create a webhook that will subscribe to one or more events.
```python
webhook = travelperk.webhooks().webhooks().create(
  'webhookName',
  'webhookUrl',
  'webhookSecret',
  ['webhookEvent1', 'wehookEvent2']
)
```

## Retrieve a webhook
[Retrieve a webhook endpoints reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#get-subscription-details).

Given a webhook id this function will get the details for an specific webhook.
```python
webhook = travelperk.webhooks().webhooks().get('webhook-id')
```

## Update a webhook
[Update a webhook endpoints reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#update-subscription).

Given an id and the attributes to update for a webhook, this function will update the webhook and set the attributes passed.
```python
webhook = travelperk.webhooks().webhooks().modify('webhook-id')
  .set_name('newName') # Update the name
  .set_enabled(False) # And disable the webhook
  .save()
```

## Test a webhook
[Test a webhook endpoints reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#delete-webhook-subscription).

Given a webhook id this function will perform a test call to the endpoint url.
```python
webhook = travelperk.webhooks().webhooks().test('webhook-id')
```

## Delete a webhook
[Delete a webhook endpoints reference on the official TravelPerk documentation](https://developers.travelperk.com/reference#delete-webhook-subscription).

Given a webhook id this function will remove the webhook.
```python
webhook = travelperk.webhooks().webhooks().delete('webhook-id')
```
