# Nyckel: Get Sample

Retrieves a sample from Nyckel.

```
POST https://connect.mindcloud.co/v2/universal/apps/nyckel/actions/get-sample/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nyckel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nyckel/actions/get-sample/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "functionId": "string",
    "sampleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nyckel/actions/get-sample/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "functionId": "string",
      "sampleId": "string"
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
| `sampleId` | string | yes | Nyckel sample identifier. |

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

Through the native Nyckel API, this operation is `GET /functions/:functionId/samples/:sampleId` (base URL `https://www.nyckel.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sample.md) for the provider-specific parameters and requirements.

