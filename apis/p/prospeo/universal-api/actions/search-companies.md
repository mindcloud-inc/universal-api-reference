# Prospeo: Search Companies

Finds companies in Prospeo.

```
POST https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/search-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Prospeo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/search-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filters": {
      "company": {
        "websites": {
          "include": [
            "microsoft.com"
          ]
        }
      }
    }
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/search-companies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filters": {"company":{"websites":{"include":["microsoft.com"]}}}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters` | object | yes | Complete company search filter configuration. Default: `{"company":{"websites":{"include":["microsoft.com"]}}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | object |  |

## Native endpoint

Through the native Prospeo API, this operation is `POST /search-company` (base URL `https://api.prospeo.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-companies.md) for the provider-specific parameters and requirements.

