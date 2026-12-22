# Adyntel: Get Domain Keywords

Retrieves paid and organic keywords for a domain in Adyntel.

```
POST https://connect.mindcloud.co/v2/universal/apps/adyntelAPI/actions/get-domain-keywords/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Adyntel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/adyntelAPI/actions/get-domain-keywords/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyDomain": "clay.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/adyntelAPI/actions/get-domain-keywords/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyDomain": "clay.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyDomain` | string | yes | Company website without www or http. Example: `clay.com`. |
| `language` | string | no | Language for keyword results. Default: `English`. |
| `limit` | number | no | Number of results to return. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "organic": {},
      "organic_percentages": {},
      "paid": {},
      "paid_percentages": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `organic` | object |  |
| `organic_percentages` | object |  |
| `paid` | object |  |
| `paid_percentages` | object |  |

## Native endpoint

Through the native Adyntel API, this operation is `POST /domain-keywords` (base URL `https://api.adyntel.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain-keywords.md) for the provider-specific parameters and requirements.

