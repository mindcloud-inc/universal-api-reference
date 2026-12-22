# HubSpot: List Business Units for User

Retrieves business units for a HubSpot user.

```
POST https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-business-units-for-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HubSpot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-business-units-for-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "123456789"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/list-business-units-for-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "123456789"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | yes | The HubSpot user ID. Example: `123456789`. |
| `name[]` | array<string> | no | A list of business unit names to filter by. Example: `Default Brand`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `properties[]` | array<string> | no | Optional business unit properties to include. Example: `logoMetadata`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "logoMetadata": {},
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | The business unit ID. |
| `logoMetadata` | object | Business unit logo metadata when requested. |
| `name` | string | The business unit name. |

## Native endpoint

Through the native HubSpot API, this operation is `GET business-units/v3/business-units/user/:userId` (base URL `https://api.hubapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-business-units-for-user.md) for the provider-specific parameters and requirements.

