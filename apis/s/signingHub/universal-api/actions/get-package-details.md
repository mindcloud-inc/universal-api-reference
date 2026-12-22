# SigningHub: Get Package Details

Retrieves package details from SigningHub.

```
POST https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/get-package-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SigningHub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/get-package-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "packageId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signingHub/actions/get-package-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "packageId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `packageId` | number | yes | Package ID of the document package. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "document_status": "string",
      "documents": [
        {}
      ],
      "name": "Ava Chen",
      "owner": {},
      "read_only": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `document_status` | string |  |
| `documents` | array<object> |  |
| `name` | string |  |
| `owner` | object |  |
| `read_only` | boolean |  |

## Native endpoint

Through the native SigningHub API, this operation is `GET /v4/packages/:packageId/details` (base URL `https://api.signinghub.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-package-details.md) for the provider-specific parameters and requirements.

