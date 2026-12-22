# serviceminder.io: Query Organizations

Finds organizations in ServiceMinder by name.

```
POST https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/query-organizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a serviceminder.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/query-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/query-organizations/run', {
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
| `nameSearch` | string | no | Search organizations by name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "includeInactive": true,
      "internalName": "Ava Chen",
      "locationId": "string",
      "message": "string",
      "organizations": [
        {}
      ],
      "postalCode": "string",
      "publicName": "Ava Chen",
      "resultCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `includeInactive` | boolean |  |
| `internalName` | string |  |
| `locationId` | string |  |
| `message` | string |  |
| `organizations` | array<object> |  |
| `postalCode` | string |  |
| `publicName` | string |  |
| `resultCode` | number |  |

## Native endpoint

Through the native serviceminder.io API, this operation is `POST /organizations/query` (base URL `https://serviceminder.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-organizations.md) for the provider-specific parameters and requirements.

