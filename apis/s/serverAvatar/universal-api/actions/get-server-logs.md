# ServerAvatar: Get Server Logs

Retrieves server logs from ServerAvatar.

```
POST https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/get-server-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServerAvatar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/get-server-logs/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/get-server-logs/run', {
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
      "logFiles": {
        "auth": {
          "log": "string"
        },
        "kern": {
          "log": "string"
        },
        "letsencrypt": {
          "log": "string"
        },
        "mail": {
          "log": "string"
        },
        "mysql/error": {
          "log": "string"
        },
        "nginx/access": {
          "log": "string"
        },
        "nginx/error": {
          "log": "string"
        },
        "php7": {
          "0-fpm": {
            "log": "string"
          },
          "1-fpm": {
            "log": "string"
          },
          "2-fpm": {
            "log": "string"
          },
          "3-fpm": {
            "log": "string"
          },
          "4-fpm": {
            "log": "string"
          }
        },
        "php8": {
          "0-fpm": {
            "log": "string"
          },
          "1-fpm": {
            "log": "string"
          },
          "2-fpm": {
            "log": "string"
          }
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `logFiles` | object |  |
| `logFiles.auth.log` | string |  |
| `logFiles.kern.log` | string |  |
| `logFiles.letsencrypt.log` | string |  |
| `logFiles.mail.log` | string |  |
| `logFiles.mysql/error.log` | string |  |
| `logFiles.nginx/access.log` | string |  |
| `logFiles.nginx/error.log` | string |  |
| `logFiles.php7.0-fpm.log` | string |  |
| `logFiles.php7.1-fpm.log` | string |  |
| `logFiles.php7.2-fpm.log` | string |  |
| `logFiles.php7.3-fpm.log` | string |  |
| `logFiles.php7.4-fpm.log` | string |  |
| `logFiles.php8.0-fpm.log` | string |  |
| `logFiles.php8.1-fpm.log` | string |  |
| `logFiles.php8.2-fpm.log` | string |  |

## Native endpoint

Through the native ServerAvatar API, this operation is `GET /organizations/{{organization}}/servers/{{server}}/logs` (base URL `https://api.serveravatar.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-server-logs.md) for the provider-specific parameters and requirements.

