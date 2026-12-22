# Algolia: Retrieve API Key Permissions

Retrieves API key permissions and restrictions from Algolia.

```
POST https://connect.mindcloud.co/v2/universal/apps/algolia/actions/retrieve-api-key-permissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Algolia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/algolia/actions/retrieve-api-key-permissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/algolia/actions/retrieve-api-key-permissions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | string | yes | API key to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acl": [
        "string"
      ],
      "createdAt": 1,
      "description": "string",
      "validity": 1,
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acl` | array<string> |  |
| `createdAt` | number |  |
| `description` | string |  |
| `validity` | number |  |
| `value` | string |  |

## Native endpoint

Through the native Algolia API, this operation is `GET /1/keys/:key` (base URL `https://{{credentials.applicationId}}.algolia.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-api-key-permissions.md) for the provider-specific parameters and requirements.

