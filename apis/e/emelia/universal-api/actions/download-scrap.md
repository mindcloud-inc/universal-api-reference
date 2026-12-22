# Emelia: Download Scrap

Retrieves a scrap download from Emelia.

```
POST https://connect.mindcloud.co/v2/universal/apps/emelia/actions/download-scrap/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Emelia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emelia/actions/download-scrap/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "format": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emelia/actions/download-scrap/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "format": "string",
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `format` | string | yes | Download format integer. Provide a number such as 0 or 1. |
| `id` | string | yes | Scrap identifier |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "downloadScrap": {}
      },
      "errors": [
        {
          "extensions": {
            "code": "string"
          },
          "locations": [
            {
              "column": 1,
              "line": 1
            }
          ],
          "message": "string",
          "path": [
            "string"
          ]
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.downloadScrap` | object |  |
| `errors[].extensions.code` | string |  |
| `errors[].locations[].column` | number |  |
| `errors[].locations[].line` | number |  |
| `errors[].message` | string |  |
| `errors[].path[]` | string |  |

## Native endpoint

Through the native Emelia API, this operation is `POST /graphql` (base URL `https://graphql.emelia.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-scrap.md) for the provider-specific parameters and requirements.

