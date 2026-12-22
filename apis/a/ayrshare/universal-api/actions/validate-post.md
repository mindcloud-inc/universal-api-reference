# Ayrshare: Validate Post

Validates a post before publishing in Ayrshare.

```
POST https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/validate-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ayrshare `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/validate-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "post": "string",
    "platforms[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ayrshare/actions/validate-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "post": "string",
      "platforms[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `post` | string | yes | Post text to validate before publishing. |
| `platforms[]` | array<string> | yes | Platforms to validate the post against. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "errors": [
        {}
      ],
      "message": "string",
      "status": "string",
      "warnings": [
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
| `code` | number | Ayrshare error code. |
| `errors` | array<object> | Validation errors. |
| `message` | string | Validation or error message. |
| `status` | string | Validation status. |
| `warnings` | array<object> | Validation warnings. |

## Native endpoint

Through the native Ayrshare API, this operation is `POST /validate/post` (base URL `https://api.ayrshare.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/validate-post.md) for the provider-specific parameters and requirements.

