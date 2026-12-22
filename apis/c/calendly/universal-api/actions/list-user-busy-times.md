# Calendly: List User Busy Times

Retrieves user busy times from Calendly.

```
POST https://connect.mindcloud.co/v2/universal/apps/calendly/actions/list-user-busy-times/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calendly `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calendly/actions/list-user-busy-times/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "user": "https://api.calendly.com/users/264e5a40-147f-45f9-a96c-a6f2f0a91dff",
    "startTime": "2026-02-26T00:00:00Z",
    "endTime": "2026-03-05T00:00:00Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calendly/actions/list-user-busy-times/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "user": "https://api.calendly.com/users/264e5a40-147f-45f9-a96c-a6f2f0a91dff",
      "startTime": "2026-02-26T00:00:00Z",
      "endTime": "2026-03-05T00:00:00Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `user` | list | yes | User URI filter. One of: `https://api.calendly.com/users/264e5a40-147f-45f9-a96c-a6f2f0a91dff`. Default: `https://api.calendly.com/users/264e5a40-147f-45f9-a96c-a6f2f0a91dff`. |
| `startTime` | date | yes | Start of interval (ISO-8601). Default: `2026-02-26T00:00:00Z`. |
| `endTime` | date | yes | End of interval (ISO-8601). Default: `2026-03-05T00:00:00Z`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "collection": [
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
| `collection` | array<object> | User busy-time intervals. |

## Native endpoint

Through the native Calendly API, this operation is `GET /user_busy_times` (base URL `https://api.calendly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-busy-times.md) for the provider-specific parameters and requirements.

