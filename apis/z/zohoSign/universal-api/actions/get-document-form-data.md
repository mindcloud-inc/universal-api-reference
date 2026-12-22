# Zoho Sign: Get Document Form Data

Retrieves document form data from Zoho Sign.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoSign/actions/get-document-form-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Sign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoSign/actions/get-document-form-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoSign/actions/get-document-form-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | string | yes | Zoho Sign request identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "documentFormData": {
        "requestName": "Ava Chen",
        "zsDocumentId": "string"
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `documentFormData` | object |  |
| `documentFormData.requestName` | string |  |
| `documentFormData.zsDocumentId` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Zoho Sign API, this operation is `GET /requests/:requestId/fielddata` (base URL `https://sign.zoho.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-document-form-data.md) for the provider-specific parameters and requirements.

