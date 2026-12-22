# Codemagic: Get Build Remote Access

Retrieves remote access details for a Codemagic build.

```
POST https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/get-build-remote-access/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codemagic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/get-build-remote-access/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "buildId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codemagic/actions/get-build-remote-access/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "buildId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `buildId` | string | yes | Codemagic build identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ssh": {},
      "vnc": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ssh` | object |  |
| `vnc` | object |  |

## Native endpoint

Through the native Codemagic API, this operation is `GET /api/v3/builds/:build_id/remote-access` (base URL `https://codemagic.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-build-remote-access.md) for the provider-specific parameters and requirements.

