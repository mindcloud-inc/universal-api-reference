# ServerAvatar: Get Server Summary

Retrieves a server summary from ServerAvatar.

```
POST https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/get-server-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServerAvatar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/get-server-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organization": "string",
    "server": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/get-server-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organization": "string",
      "server": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organization` | string | yes |  |
| `server` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "summary": {
        "applications": 1,
        "cronjobs": 1,
        "databases": 1,
        "systemUsers": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `summary` | object |  |
| `summary.applications` | number |  |
| `summary.cronjobs` | number |  |
| `summary.databases` | number |  |
| `summary.systemUsers` | number |  |

## Native endpoint

Through the native ServerAvatar API, this operation is `GET /organizations/{{organization}}/servers/{{server}}/summary` (base URL `https://api.serveravatar.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-server-summary.md) for the provider-specific parameters and requirements.

