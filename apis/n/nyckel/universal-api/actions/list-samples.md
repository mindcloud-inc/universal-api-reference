# Nyckel: List Samples

Retrieves samples from Nyckel.

```
POST https://connect.mindcloud.co/v2/universal/apps/nyckel/actions/list-samples/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nyckel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nyckel/actions/list-samples/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "functionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nyckel/actions/list-samples/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "functionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `functionId` | string | yes | Nyckel function identifier. |
| `count` | number | no | Maximum number of samples to return. |
| `startIndex` | number | no | Zero-based sample offset for pagination. |
| `externalId` | string | no | Filter samples by external ID. |
| `annotated` | boolean | no | Filter samples that have annotations. |
| `predicted` | boolean | no | Filter samples that have predictions. |
| `sortBy` | string | no | Sort field. |
| `sortOrder` | string | no | Sort direction. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string",
      "externalId": "string",
      "id": "string",
      "sampleSets": [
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
| `data` | string |  |
| `externalId` | string |  |
| `id` | string |  |
| `sampleSets` | array<object> |  |

## Native endpoint

Through the native Nyckel API, this operation is `GET /functions/:functionId/samples` (base URL `https://www.nyckel.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-samples.md) for the provider-specific parameters and requirements.

