# E2B: Get Template By Alias

Finds a template in E2B by alias.

```
POST https://connect.mindcloud.co/v2/universal/apps/e2B/actions/get-template-by-alias/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a E2B `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/e2B/actions/get-template-by-alias/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "alias": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/e2B/actions/get-template-by-alias/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "alias": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `alias` | string | yes | Template alias to check. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "public": true,
      "templateID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `public` | boolean | Whether the template is public. |
| `templateID` | string | Identifier of the template. |

## Native endpoint

Through the native E2B API, this operation is `GET /templates/aliases/{alias}` (base URL `https://api.e2b.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-template-by-alias.md) for the provider-specific parameters and requirements.

