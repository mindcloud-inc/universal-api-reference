# Mekari Qontak: List Pipeline Stages

Retrieves pipeline stages from Mekari Qontak.

```
POST https://connect.mindcloud.co/v2/universal/apps/mekariQontak/actions/get-stages-from-pipeline/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mekari Qontak `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mekariQontak/actions/get-stages-from-pipeline/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mekariQontak/actions/get-stages-from-pipeline/run', {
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
| `id` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currentData": 1,
      "meta": {
        "developerMessage": "string",
        "errorCode": "string",
        "info": "string",
        "message": "string",
        "status": 1,
        "type": "string"
      },
      "page": 1,
      "response": [
        {}
      ],
      "totalData": 1,
      "totalPage": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentData` | number |  |
| `meta` | object |  |
| `meta.developerMessage` | string |  |
| `meta.errorCode` | string |  |
| `meta.info` | string |  |
| `meta.message` | string |  |
| `meta.status` | number |  |
| `meta.type` | string |  |
| `page` | number |  |
| `response` | array<object> |  |
| `totalData` | number |  |
| `totalPage` | number |  |

## Native endpoint

Through the native Mekari Qontak API, this operation is `GET qontak/crm/pipelines/:id/stages` (base URL `https://api.mekari.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-stages-from-pipeline.md) for the provider-specific parameters and requirements.

