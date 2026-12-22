# Bitly: Get Organization Shorten Counts By Group

Retrieves organization shorten counts by group in Bitly.

```
POST https://connect.mindcloud.co/v2/universal/apps/bitly/actions/get-organization-shorten-counts-by-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bitly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitly/actions/get-organization-shorten-counts-by-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationGuid": "string",
    "unit": "string",
    "units": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bitly/actions/get-organization-shorten-counts-by-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationGuid": "string",
      "unit": "string",
      "units": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationGuid` | string | yes |  |
| `unit` | string | yes |  |
| `unitReference` | string | no |  |
| `units` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "facet": "string",
      "metrics": [
        {
          "key": "string",
          "value": 1
        }
      ],
      "unit": "string",
      "unitReference": "string",
      "units": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `facet` | string |  |
| `metrics[].key` | string |  |
| `metrics[].value` | number |  |
| `unit` | string |  |
| `unitReference` | string |  |
| `units` | number |  |

## Native endpoint

Through the native Bitly API, this operation is `GET /organizations/:organization_guid/shorten_counts_by_group` (base URL `https://api-ssl.bitly.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-shorten-counts-by-group.md) for the provider-specific parameters and requirements.

