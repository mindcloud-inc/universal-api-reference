# NobelSMS: List Blacklist Entries

Retrieves blacklist entries from NobelSMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/nobelSMS/actions/list-blacklist-entries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NobelSMS `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nobelSMS/actions/list-blacklist-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nobelSMS/actions/list-blacklist-entries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bnumber` | number | no | B-number. |
| `tagIds` | string | no | Comma-separated list of tag IDs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bnumber": "string",
      "id": 1,
      "tag_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bnumber` | string |  |
| `id` | number |  |
| `tag_id` | number |  |

## Native endpoint

Through the native NobelSMS API, this operation is `GET /black_list` (base URL `https://api.nobelsms.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-blacklist-entries.md) for the provider-specific parameters and requirements.

