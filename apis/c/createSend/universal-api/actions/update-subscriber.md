# CreateSend: Update Subscriber

Updates an existing subscriber in CreateSend by email address.

```
POST https://connect.mindcloud.co/v2/universal/apps/createSend/actions/update-subscriber/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CreateSend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/createSend/actions/update-subscriber/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "string",
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/createSend/actions/update-subscriber/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "string",
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes |  |
| `email` | string | yes |  |
| `emailAddress` | string | no |  |
| `name` | string | no |  |
| `resubscribe` | boolean | no |  |
| `restartSubscriptionBasedAutoresponders` | boolean | no |  |
| `consentToTrack` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the subscriber update request succeeded. |

## Native endpoint

Through the native CreateSend API, this operation is `PUT /subscribers/:listId.json` (base URL `https://api.createsend.com/api/v3.3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-subscriber.md) for the provider-specific parameters and requirements.

