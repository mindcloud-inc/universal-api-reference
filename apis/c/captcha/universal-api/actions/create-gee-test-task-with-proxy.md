# 2Captcha: Create GeeTest Task With Proxy

Creates a proxied GeeTest task in 2Captcha.

```
POST https://connect.mindcloud.co/v2/universal/apps/captcha/actions/create-gee-test-task-with-proxy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Captcha `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/captcha/actions/create-gee-test-task-with-proxy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "task.websiteURL": "https://example.com",
    "task.gt": "string",
    "task.challenge": "string",
    "task.proxyType": "string",
    "task.proxyAddress": "string",
    "task.proxyPort": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/captcha/actions/create-gee-test-task-with-proxy/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "task.websiteURL": "https://example.com",
      "task.gt": "string",
      "task.challenge": "string",
      "task.proxyType": "string",
      "task.proxyAddress": "string",
      "task.proxyPort": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `task.websiteURL` | string | yes |  |
| `task.gt` | string | yes |  |
| `task.challenge` | string | yes |  |
| `task.geetestApiServerSubdomain` | string | no |  |
| `task.userAgent` | string | no |  |
| `task.version` | number | no |  |
| `task.initParameters` | object | no |  |
| `task.riskType` | string | no |  |
| `task.proxyType` | string | yes | Proxy type: http, socks4, or socks5. |
| `task.proxyAddress` | string | yes | Proxy IP address or hostname. |
| `task.proxyPort` | number | yes | Proxy port. |
| `task.proxyLogin` | string | no | Proxy login for basic authentication. |
| `task.proxyPassword` | string | no | Proxy password for basic authentication. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorId": 1,
      "taskId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errorId` | number | 2Captcha error id. 0 means success. |
| `taskId` | number | Created 2Captcha task id. |

## Native endpoint

Through the native 2Captcha API, this operation is `POST /createTask` (base URL `https://api.2captcha.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-gee-test-task-with-proxy.md) for the provider-specific parameters and requirements.

