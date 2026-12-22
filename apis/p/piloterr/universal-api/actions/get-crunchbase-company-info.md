# Piloterr: Get Crunchbase Company Info



```
POST https://connect.mindcloud.co/v2/universal/apps/piloterr/actions/get-crunchbase-company-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Piloterr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piloterr/actions/get-crunchbase-company-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piloterr/actions/get-crunchbase-company-info/run', {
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
| `domain` | string | no | Domain for Crunchbase reverse company lookup. |
| `query` | string | no | Crunchbase company name, UUID, or URL. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyType": "string",
      "employeeCount": "string",
      "headline": "string",
      "name": "Ava Chen",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyType` | string |  |
| `employeeCount` | string |  |
| `headline` | string |  |
| `name` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Piloterr API, this operation is `GET /crunchbase/company/info` (base URL `https://api.piloterr.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-crunchbase-company-info.md) for the provider-specific parameters and requirements.

