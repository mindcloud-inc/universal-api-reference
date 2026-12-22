# Smsmobileapi: List Missed Calls

Retrieves missed calls from Smsmobileapi.

```
POST https://connect.mindcloud.co/v2/universal/apps/smsmobileapi/actions/list-missed-calls/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smsmobileapi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smsmobileapi/actions/list-missed-calls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smsmobileapi/actions/list-missed-calls/run', {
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
| `offset` | number | no | Pagination offset. The provider defaults this to 0. |
| `limit` | number | no | Maximum number of rows to return. The provider defaults to 100 and caps at 500. |
| `search` | string | no | Search by caller number or cached contact name. |
| `date_start` | date | no | Only include calls from this day onward. |
| `date_end` | date | no | Only include calls up to this day. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "data": [
        {}
      ],
      "limit": 1,
      "offset": 1,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Number of rows returned in data. |
| `data` | array<object> | Missed call rows returned by the provider. |
| `limit` | number | Pagination limit applied by the provider. |
| `offset` | number | Pagination offset applied by the provider. |
| `success` | boolean | Whether the missed-calls lookup succeeded. |

## Native endpoint

Through the native Smsmobileapi API, this operation is `GET /call/missed/list/` (base URL `https://api.smsmobileapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-missed-calls.md) for the provider-specific parameters and requirements.

