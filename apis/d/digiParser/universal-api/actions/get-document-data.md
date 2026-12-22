# DigiParser: Get Document Data



```
POST https://connect.mindcloud.co/v2/universal/apps/digiParser/actions/get-document-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DigiParser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digiParser/actions/get-document-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parserId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digiParser/actions/get-document-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "parserId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `parserId` | string | yes | Parser UUID from DigiParser Parser Settings -> General Settings. |
| `documentId` | string | no | Document UUID returned by a DigiParser upload response. |
| `externalId` | string | no | External tracking ID provided during upload. Use this instead of Document ID when you do not have the DigiParser document UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "metadata": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Extracted parser fields keyed by DigiParser field name. |
| `metadata` | object | Document metadata including IDs, URLs, processing state, timestamps, and file details. |

## Native endpoint

Through the native DigiParser API, this operation is `GET /api/v1/process/:parserId/files/data` (base URL `https://app.digiparser.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document-data.md) for the provider-specific parameters and requirements.

