# Pantry: Update Pantry Details

Updates pantry details in Pantry.

```
POST https://connect.mindcloud.co/v2/universal/apps/pantry/actions/update-pantry-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pantry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pantry/actions/update-pantry-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pantry/actions/update-pantry-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | no | Updated pantry name. Example: `Mindcloud`. |
| `description` | string | no | Updated pantry description. Example: `defaultDescription`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "baskets": [
        {}
      ],
      "description": "string",
      "errors": [
        "string"
      ],
      "name": "Ava Chen",
      "notifications": true,
      "percentFull": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baskets` | array<object> |  |
| `description` | string |  |
| `errors` | array<string> |  |
| `name` | string |  |
| `notifications` | boolean |  |
| `percentFull` | number |  |

## Native endpoint

Through the native Pantry API, this operation is `PUT /pantry/:pantryId` (base URL `https://getpantry.cloud/apiv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-pantry-details.md) for the provider-specific parameters and requirements.

