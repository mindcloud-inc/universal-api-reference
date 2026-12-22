# Planday: Get Portal Information

Retrieves basic portal details from Planday.

```
POST https://connect.mindcloud.co/v2/universal/apps/planday/actions/get-portal-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Planday `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planday/actions/get-portal-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planday/actions/get-portal-information/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "aliases": [
        "string"
      ],
      "companyName": "Ava Chen",
      "country": "string",
      "id": 1,
      "maxDepartments": 1,
      "name": "Ava Chen",
      "timeZone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aliases` | array<string> |  |
| `companyName` | string |  |
| `country` | string |  |
| `id` | number |  |
| `maxDepartments` | number |  |
| `name` | string |  |
| `timeZone` | string |  |

## Native endpoint

Through the native Planday API, this operation is `GET /portal/v1.0/info` (base URL `https://openapi.planday.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-portal-information.md) for the provider-specific parameters and requirements.

