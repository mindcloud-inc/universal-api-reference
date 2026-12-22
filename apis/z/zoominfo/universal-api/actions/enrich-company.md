# Zoominfo: Enrich Company

Enriches a company with ZoomInfo data.

```
POST https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/enrich-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoominfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/enrich-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "matchCompanyInput[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/enrich-company/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "matchCompanyInput[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `matchCompanyInput[]` | array<object> | yes | Array of company match objects. Each object can include fields such as companyId, companyName, companyWebsite, companyTicker, companyPhone, or companyCountry. |
| `outputFields[]` | array<string> | no | Array of response field names to return. Accepts multiple values as an array. Default: `["id","ticker","name","website","domainList"]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domainList": [
        "string"
      ],
      "id": 1,
      "name": "Ava Chen",
      "ticker": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domainList` | array<string> |  |
| `id` | number |  |
| `name` | string |  |
| `ticker` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Zoominfo API, this operation is `POST enrich/company` (base URL `https://api.zoominfo.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/enrich-company.md) for the provider-specific parameters and requirements.

