# Coresignal: Bulk Collect Base Companies By Filters

Creates a bulk base company collection request in Coresignal.

```
POST https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/bulk-collect-base-companies-by-filters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coresignal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/bulk-collect-base-companies-by-filters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filters": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coresignal/actions/bulk-collect-base-companies-by-filters/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filters": "[object Object]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters` | object | yes | Base Company bulk-collect filters object. Example: `[object Object]`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Maximum number of companies to queue in the bulk data request. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "location": "string",
      "request_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `location` | string |  |
| `request_id` | string |  |

## Native endpoint

Through the native Coresignal API, this operation is `POST /data_requests/company_base/filter` (base URL `https://api.coresignal.com/cdapi/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-collect-base-companies-by-filters.md) for the provider-specific parameters and requirements.

