# SparkPost: Create Tracking Domain



```
POST https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/create-tracking-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SparkPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/create-tracking-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "track-codex-stage3-20260324-b.net"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sparkPost/actions/create-tracking-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "track-codex-stage3-20260324-b.net"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Tracking domain to create. Default: `track-codex-stage3-20260324-b.net`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string |  |

## Native endpoint

Through the native SparkPost API, this operation is `POST /tracking-domains` (base URL `https://api.sparkpost.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-tracking-domain.md) for the provider-specific parameters and requirements.

