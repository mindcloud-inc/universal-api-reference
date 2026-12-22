# Zapier NLA: List Directory Actions



```
POST https://connect.mindcloud.co/v2/universal/apps/zapierNLA/actions/list-directory-actions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zapier NLA `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zapierNLA/actions/list-directory-actions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zapierNLA/actions/list-directory-actions/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | no | Search term for directory actions. |
| `includeExposed` | boolean | no | Include actions currently exposed by the Zapier account. Default: `false`. |
| `count` | number | no | Maximum number of directory actions to return. Default: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "app": {},
      "configuration_link": "https://example.com",
      "key": "string",
      "name": "Ava Chen",
      "results": [
        {}
      ],
      "score": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `app` | object |  |
| `configuration_link` | string |  |
| `key` | string |  |
| `name` | string |  |
| `results` | array<object> |  |
| `score` | number |  |
| `type` | string |  |

## Native endpoint

Through the native Zapier NLA API, this operation is `GET /api/v1/search/actions/` (base URL `https://actions.zapier.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-directory-actions.md) for the provider-specific parameters and requirements.

