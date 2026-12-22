# NewsData.io: Count Archived News



```
POST https://connect.mindcloud.co/v2/universal/apps/newsDataio/actions/count-archived-news/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NewsData.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/newsDataio/actions/count-archived-news/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromDate": "2026-04-20",
    "toDate": "2026-04-21"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/newsDataio/actions/count-archived-news/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromDate": "2026-04-20",
      "toDate": "2026-04-21"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fromDate` | string | yes | Start date for archive count calculation. Use `YYYY-MM-DD` or `YYYY-MM-DD HH:MM:SS`. Example: `2026-04-20`. |
| `interval` | string | no | Grouping interval for count results. |
| `q` | string | no | Keyword or phrase used for archive count estimation. |
| `toDate` | string | yes | End date for archive count calculation. Use `YYYY-MM-DD` or `YYYY-MM-DD HH:MM:SS`. Example: `2026-04-21`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": [
        {}
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results` | array<object> | Returned count rows. |
| `status` | string | Request status. |

## Native endpoint

Through the native NewsData.io API, this operation is `GET /count` (base URL `https://newsdata.io/api/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/count-archived-news.md) for the provider-specific parameters and requirements.

