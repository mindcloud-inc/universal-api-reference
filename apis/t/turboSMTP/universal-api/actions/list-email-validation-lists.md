# turboSMTP: List Email Validation Lists

Retrieves email validation lists from turboSMTP.

```
POST https://connect.mindcloud.co/v2/universal/apps/turboSMTP/actions/list-email-validation-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a turboSMTP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/turboSMTP/actions/list-email-validation-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "2026-04-01",
    "to": "2026-04-02"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/turboSMTP/actions/list-email-validation-lists/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "2026-04-01",
      "to": "2026-04-02"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | Start date in YYYY-MM-DD format. Example: `2026-04-01`. |
| `to` | string | yes | End date in YYYY-MM-DD format. Example: `2026-04-02`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "results": [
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
| `count` | number | Total number of email validation lists in the selected date range. |
| `results` | array<object> | Email validation lists returned by turboSMTP. |

## Native endpoint

Through the native turboSMTP API, this operation is `GET /emailvalidation/lists` (base URL `https://pro.api.serversmtp.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-email-validation-lists.md) for the provider-specific parameters and requirements.

