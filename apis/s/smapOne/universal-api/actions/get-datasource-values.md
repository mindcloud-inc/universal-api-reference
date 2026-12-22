# smapOne: Get datasource values

Retrieves data source values from smapOne.

```
POST https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/get-datasource-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smapOne `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/get-datasource-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data_source_id": "string",
    "data_source_version": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smapOne/actions/get-datasource-values/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data_source_id": "string",
      "data_source_version": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `data_source_id` | string | yes | The datasource id. |
| `data_source_version` | string | yes | The datasource version number, for example 1.0. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "title": "string",
      "value": "string",
      "values": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `title` | string |  |
| `value` | string |  |
| `values` | array<object> |  |

## Native endpoint

Through the native smapOne API, this operation is `GET /intern/DataSource/{dataSourceId}/Versions/{dataSourceVersion}/Definition/Values` (base URL `https://platform.smapone.com/Backend`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-datasource-values.md) for the provider-specific parameters and requirements.

