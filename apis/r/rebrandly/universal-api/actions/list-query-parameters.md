# Rebrandly: List Query Parameters

Retrieves query parameters for a template in Rebrandly.

```
POST https://connect.mindcloud.co/v2/universal/apps/rebrandly/actions/list-query-parameters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rebrandly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rebrandly/actions/list-query-parameters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "templateId": "93a7720c6c684c2d91e3522d5672d7b5"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rebrandly/actions/list-query-parameters/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "templateId": "93a7720c6c684c2d91e3522d5672d7b5"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `templateId` | string | yes | Template identifier returned by List Templates. Example: `93a7720c6c684c2d91e3522d5672d7b5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "extra": {
        "metadata": {
          "family": "string"
        }
      },
      "format": "string",
      "id": "string",
      "key": "string",
      "label": "string",
      "placeholder": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `extra.metadata.family` | string |  |
| `format` | string |  |
| `id` | string |  |
| `key` | string |  |
| `label` | string |  |
| `placeholder` | string |  |

## Native endpoint

Through the native Rebrandly API, this operation is `GET https://templating.rebrandly.com/v1/url/querystring/templates/:templateId/params` (base URL `https://api.rebrandly.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-query-parameters.md) for the provider-specific parameters and requirements.

