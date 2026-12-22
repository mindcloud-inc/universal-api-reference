# Control D: List Profile Services

Retrieves services for a profile from Control D.

```
POST https://connect.mindcloud.co/v2/universal/apps/controlD/actions/list-profile-services/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Control D `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/controlD/actions/list-profile-services/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/controlD/actions/list-profile-services/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "profileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `profileId` | string | yes | Primary key (PK) of the profile |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action": {},
      "category": "string",
      "locations": [
        "string"
      ],
      "name": "Ava Chen",
      "PK": "string",
      "unlock_location": "string",
      "warning": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action` | object |  |
| `category` | string |  |
| `locations` | array<string> |  |
| `name` | string |  |
| `PK` | string |  |
| `unlock_location` | string |  |
| `warning` | string |  |

## Native endpoint

Through the native Control D API, this operation is `GET /profiles/:profileId/services` (base URL `https://api.controld.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-profile-services.md) for the provider-specific parameters and requirements.

