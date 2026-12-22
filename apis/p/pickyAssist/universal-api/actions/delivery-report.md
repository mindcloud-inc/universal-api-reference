# Picky Assist: Delivery Report



```
POST https://connect.mindcloud.co/v2/universal/apps/pickyAssist/actions/delivery-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Picky Assist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pickyAssist/actions/delivery-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "push_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pickyAssist/actions/delivery-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "push_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `push_id` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "application": "string",
      "data": [
        {
          "error_code": "string",
          "msg_id": "string",
          "number": "string",
          "status": "string"
        }
      ],
      "message_type": "string",
      "project_id": "string",
      "push_id": 1,
      "time": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `application` | string |  |
| `data[].error_code` | string |  |
| `data[].msg_id` | string |  |
| `data[].number` | string |  |
| `data[].status` | string |  |
| `message_type` | string |  |
| `project_id` | string |  |
| `push_id` | number |  |
| `time` | string |  |

## Native endpoint

Through the native Picky Assist API, this operation is `POST /delivery-report` (base URL `https://app.pickyassist.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delivery-report.md) for the provider-specific parameters and requirements.

