# Eduzz: List Subscriptions

Retrieves subscription details from Eduzz for a date range.

```
POST https://connect.mindcloud.co/v2/universal/apps/eduzz/actions/list-subscriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eduzz `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eduzz/actions/list-subscriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endDate": "2026-03-18",
    "filterBy": "creation",
    "startDate": "2024-01-01"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eduzz/actions/list-subscriptions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endDate": "2026-03-18",
      "filterBy": "creation",
      "startDate": "2024-01-01"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endDate` | string | yes | Include subscriptions through this date. Example: `2026-03-18`. |
| `filterBy` | string | yes | Eduzz date field to filter subscriptions by. Example: `creation`. |
| `startDate` | string | yes | Include subscriptions from this date onward. Example: `2024-01-01`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Eduzz API returns.

## Native endpoint

Through the native Eduzz API, this operation is `GET /myeduzz/v1/subscriptions` (base URL `https://api.eduzz.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subscriptions.md) for the provider-specific parameters and requirements.

