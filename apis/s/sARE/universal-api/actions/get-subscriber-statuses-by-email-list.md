# SARE: Get Subscriber Statuses By Email List

Retrieves subscriber statuses from SARE by email address list.

```
POST https://connect.mindcloud.co/v2/universal/apps/sARE/actions/get-subscriber-statuses-by-email-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SARE `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sARE/actions/get-subscriber-statuses-by-email-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emails[]": [
      {}
    ],
    "page": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sARE/actions/get-subscriber-statuses-by-email-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emails[]": [{}],
      "page": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `emails[]` | array<object> | yes | Array of email lookup objects for the SARE status route. |
| `page` | number | yes | Zero-based page number for the SARE route. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SARE API returns.

## Native endpoint

Through the native SARE API, this operation is `POST /email/status_by_email_list/:page` (base URL `https://s.enewsletter.pl/api/v1/{{credentials.uid}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-subscriber-statuses-by-email-list.md) for the provider-specific parameters and requirements.

