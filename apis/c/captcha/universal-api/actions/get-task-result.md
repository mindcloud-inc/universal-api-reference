# 2Captcha: Get Task Result

Retrieves the current result for a 2Captcha task.

```
POST https://connect.mindcloud.co/v2/universal/apps/captcha/actions/get-task-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Captcha `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/captcha/actions/get-task-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/captcha/actions/get-task-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | number | yes | 2Captcha task id returned by createTask. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cost": "string",
      "createTime": 1,
      "endTime": 1,
      "errorId": 1,
      "ip": "string",
      "solution": {},
      "solveCount": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cost` | string |  |
| `createTime` | number |  |
| `endTime` | number |  |
| `errorId` | number |  |
| `ip` | string |  |
| `solution` | object |  |
| `solveCount` | number |  |
| `status` | string |  |

## Native endpoint

Through the native 2Captcha API, this operation is `POST /getTaskResult` (base URL `https://api.2captcha.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task-result.md) for the provider-specific parameters and requirements.

