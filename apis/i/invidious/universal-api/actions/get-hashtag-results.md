# Invidious: Get Hashtag Results



```
POST https://connect.mindcloud.co/v2/universal/apps/invidious/actions/get-hashtag-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Invidious `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invidious/actions/get-hashtag-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tag": "music"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invidious/actions/get-hashtag-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tag": "music"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Hashtag result page number. Example: `1`. |
| `tag` | string | yes | Hashtag without the # prefix. Example: `music`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "continuation": "string",
      "tag": "string",
      "videos": [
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
| `continuation` | string |  |
| `tag` | string |  |
| `videos` | array<object> |  |

## Native endpoint

Through the native Invidious API, this operation is `GET /hashtag/:tag` (base URL `{{credentials.instanceUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-hashtag-results.md) for the provider-specific parameters and requirements.

