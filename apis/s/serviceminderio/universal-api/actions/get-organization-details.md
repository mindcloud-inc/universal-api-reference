# serviceminder.io: Get Organization Details

Retrieves organization details from ServiceMinder.

```
POST https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/get-organization-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a serviceminder.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/get-organization-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/get-organization-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | number | yes | Organization identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customFields": [
        {}
      ],
      "internalName": "Ava Chen",
      "locationId": "string",
      "message": "string",
      "name": "Ava Chen",
      "organizationId": 1,
      "resultCode": 1,
      "serviceAgents": [
        {}
      ],
      "services": [
        {}
      ],
      "users": [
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
| `customFields` | array<object> |  |
| `internalName` | string |  |
| `locationId` | string |  |
| `message` | string |  |
| `name` | string |  |
| `organizationId` | number |  |
| `resultCode` | number |  |
| `serviceAgents` | array<object> |  |
| `services` | array<object> |  |
| `users` | array<object> |  |

## Native endpoint

Through the native serviceminder.io API, this operation is `POST /organizations/details` (base URL `https://serviceminder.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-details.md) for the provider-specific parameters and requirements.

