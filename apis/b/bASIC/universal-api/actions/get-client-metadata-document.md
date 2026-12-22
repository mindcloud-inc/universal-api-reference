# BASIC: Get client metadata document

Retrieves a client metadata document from BASIC.

```
POST https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/get-client-metadata-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BASIC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/get-client-metadata-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bASIC/actions/get-client-metadata-document/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "application_type": "string",
      "client_id": "string",
      "client_name": "Ava Chen",
      "client_uri": "string",
      "grant_types": [
        [
          "string"
        ]
      ],
      "logo_uri": "string",
      "redirect_uris": [
        [
          "string"
        ]
      ],
      "response_types": [
        [
          "string"
        ]
      ],
      "schema": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `application_type` | string |  |
| `client_id` | string |  |
| `client_name` | string |  |
| `client_uri` | string |  |
| `grant_types[]` | array<string> |  |
| `logo_uri` | string |  |
| `redirect_uris[]` | array<string> |  |
| `response_types[]` | array<string> |  |
| `schema` | object |  |

## Native endpoint

Through the native BASIC API, this operation is `GET /projects/{id}/client-metadata.json` (base URL `https://api.basic.tech`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-client-metadata-document.md) for the provider-specific parameters and requirements.

