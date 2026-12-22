# Smsmobileapi: List API Sent SMS

Retrieves SMS messages sent through Smsmobileapi.

```
POST https://connect.mindcloud.co/v2/universal/apps/smsmobileapi/actions/list-api-sent-sms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smsmobileapi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smsmobileapi/actions/list-api-sent-sms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smsmobileapi/actions/list-api-sent-sms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `guid_message` | string | no | Filter the log to one exact SMS GUID. |
| `keyword` | string | no | Filter by recipient number or message content. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `error_api` | list | no | Only return SMS entries that have an API request error. One of: `1`. |
| `error_mobile` | list | no | Only return SMS entries that have a mobile processing error. One of: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | object | Provider envelope containing the API SMS log result, including the error code and SMS entries array. |

## Native endpoint

Through the native Smsmobileapi API, this operation is `GET /log/sent/sms/` (base URL `https://api.smsmobileapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-api-sent-sms.md) for the provider-specific parameters and requirements.

