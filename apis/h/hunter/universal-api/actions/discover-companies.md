# Hunter: Discover Companies



```
POST https://connect.mindcloud.co/v2/universal/apps/hunter/actions/discover-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hunter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hunter/actions/discover-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hunter/actions/discover-companies/run', {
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
| `query` | string | no |  |
| `organization` | object | no |  |
| `similarTo` | string | no |  |
| `headquartersLocation` | object | no |  |
| `industry` | object | no |  |
| `headcount` | string | no |  |
| `companyType` | object | no |  |
| `yearFounded` | object | no |  |
| `keywords` | object | no |  |
| `technology` | object | no |  |
| `funding` | object | no |  |
| `limit` | number | no |  |
| `offset` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": "string",
      "emailsCount": {},
      "organization": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string |  |
| `emailsCount` | object |  |
| `organization` | string |  |

## Native endpoint

Through the native Hunter API, this operation is `POST /discover` (base URL `https://api.hunter.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/discover-companies.md) for the provider-specific parameters and requirements.

