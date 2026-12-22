# Journy.io: Get Tracking Snippet



```
POST https://connect.mindcloud.co/v2/universal/apps/journyio/actions/get-tracking-snippet/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Journy.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/journyio/actions/get-tracking-snippet/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/journyio/actions/get-tracking-snippet/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | The domain you want to receive a snippet for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": "string",
      "snippet": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string |  |
| `snippet` | string |  |

## Native endpoint

Through the native Journy.io API, this operation is `GET /tracking/snippet` (base URL `https://api.journy.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tracking-snippet.md) for the provider-specific parameters and requirements.

