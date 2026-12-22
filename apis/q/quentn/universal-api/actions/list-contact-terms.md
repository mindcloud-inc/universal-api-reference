# Quentn: List Contact Terms



```
POST https://connect.mindcloud.co/v2/universal/apps/quentn/actions/list-contact-terms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quentn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quentn/actions/list-contact-terms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contact_id": "123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quentn/actions/list-contact-terms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contact_id": "123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contact_id` | number | yes | The numeric Quentn contact id whose terms you want to list. Example: `123`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "terms": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `terms` | array<object> |  |

## Native endpoint

Through the native Quentn API, this operation is `GET /contact/:contact_id/terms` (base URL `https://tbg6y3.us-1.quentn.com/public/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contact-terms.md) for the provider-specific parameters and requirements.

