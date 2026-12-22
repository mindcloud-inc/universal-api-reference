# Subpage: List New Leads



```
POST https://connect.mindcloud.co/v2/universal/apps/subpage/actions/list-new-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Subpage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/subpage/actions/list-new-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/subpage/actions/list-new-leads/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "browser": "string",
      "city": "string",
      "country": "string",
      "countryName": "Ava Chen",
      "displayDate": "string",
      "ebook": true,
      "email": "ava@example.com",
      "id": "string",
      "os": "string",
      "timestamp": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `browser` | string | Lead browser. |
| `city` | string | Lead city. |
| `country` | string | Lead country code. |
| `countryName` | string | Lead country name. |
| `displayDate` | string | Display-ready event timestamp. |
| `ebook` | boolean | Whether the lead requested an ebook. |
| `email` | string | Lead email address. |
| `id` | string | Unique Subpage lead identifier. |
| `os` | string | Lead operating system. |
| `timestamp` | number | Lead event timestamp in milliseconds. |

## Native endpoint

Through the native Subpage API, this operation is `GET /call/api/zapier/listtrigger` (base URL `https://editor.subpage.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-new-leads.md) for the provider-specific parameters and requirements.

