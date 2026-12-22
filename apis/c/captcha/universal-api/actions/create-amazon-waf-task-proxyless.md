# 2Captcha: Create Amazon WAF Task Proxyless

Creates a proxyless Amazon WAF captcha task in 2Captcha.

```
POST https://connect.mindcloud.co/v2/universal/apps/captcha/actions/create-amazon-waf-task-proxyless/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Captcha `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/captcha/actions/create-amazon-waf-task-proxyless/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "task.websiteURL": "https://example.com",
    "task.websiteKey": "string",
    "task.iv": "string",
    "task.context": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/captcha/actions/create-amazon-waf-task-proxyless/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "task.websiteURL": "https://example.com",
      "task.websiteKey": "string",
      "task.iv": "string",
      "task.context": "string"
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
| `task.websiteKey` | string | yes |  |
| `task.iv` | string | yes |  |
| `task.context` | string | yes |  |
| `task.challengeScript` | string | no |  |
| `task.captchaScript` | string | no |  |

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

Through the native 2Captcha API, this operation is `POST /createTask` (base URL `https://api.2captcha.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-amazon-waf-task-proxyless.md) for the provider-specific parameters and requirements.

