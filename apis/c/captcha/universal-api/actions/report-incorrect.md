# 2Captcha: Report Incorrect

Marks a 2Captcha task result as incorrect.

```
POST https://connect.mindcloud.co/v2/universal/apps/captcha/actions/report-incorrect/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Captcha `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/captcha/actions/report-incorrect/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/captcha/actions/report-incorrect/run', {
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
| `taskId` | number | yes | Task id to report as incorrectly solved. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "errorId": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errorId` | number |  |
| `status` | string |  |

## Native endpoint

Through the native 2Captcha API, this operation is `POST /reportIncorrect` (base URL `https://api.2captcha.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/report-incorrect.md) for the provider-specific parameters and requirements.

