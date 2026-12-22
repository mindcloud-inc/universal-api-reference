# Campaign Refinery: Get Tags

Retrieves all tags from Campaign Refinery.

```
POST https://connect.mindcloud.co/v2/universal/apps/campaignRefinery/actions/get-tags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Campaign Refinery `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campaignRefinery/actions/get-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/campaignRefinery/actions/get-tags/run', {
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
      "parent_tag_id": 1,
      "tag_created_dts": "2026-05-07T12:00:00.000Z",
      "tag_id": 1,
      "tag_name": "Ava Chen",
      "tag_uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `parent_tag_id` | number | Parent tag ID when the tag is nested. |
| `tag_created_dts` | date | Tag creation timestamp. |
| `tag_id` | number | Campaign Refinery numeric tag ID. |
| `tag_name` | string | Tag name. |
| `tag_uuid` | string | Campaign Refinery tag UUID. |

## Native endpoint

Through the native Campaign Refinery API, this operation is `GET /tags/get-tags` (base URL `https://app.campaignrefinery.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tags.md) for the provider-specific parameters and requirements.

