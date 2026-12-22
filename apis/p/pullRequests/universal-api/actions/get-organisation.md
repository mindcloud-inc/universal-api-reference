# 24 Pull Requests: Get Organisation

Retrieves an organisation from 24 Pull Requests.

```
POST https://connect.mindcloud.co/v2/universal/apps/pullRequests/actions/get-organisation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 24 Pull Requests `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pullRequests/actions/get-organisation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "login": "uswitch"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pullRequests/actions/get-organisation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "login": "uswitch"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `login` | string | yes | Organisation login from the 24 Pull Requests organisation URL. Example: `uswitch`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatar_url": "https://example.com",
      "link": "https://example.com",
      "login": "string",
      "users": [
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
| `avatar_url` | string | Organisation avatar URL. |
| `link` | string | Organisation page URL. |
| `login` | string | Organisation login. |
| `users` | array<object> | Organisation users. |

## Native endpoint

Through the native 24 Pull Requests API, this operation is `GET /organisations/:login.json` (base URL `https://24pullrequests.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organisation.md) for the provider-specific parameters and requirements.

