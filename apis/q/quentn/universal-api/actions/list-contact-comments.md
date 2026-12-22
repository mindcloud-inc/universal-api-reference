# Quentn: List Contact Comments



```
POST https://connect.mindcloud.co/v2/universal/apps/quentn/actions/list-contact-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quentn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quentn/actions/list-contact-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quentn/actions/list-contact-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": "123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | number | yes | Numeric Quentn contact id. Example: `123`. |
| `range` | number | no | Zero-based comment range offset. Default is 0. Example: `0`. |
| `limit` | number | no | Maximum number of comments to return. Default is 50 and upper limit is 50. Example: `50`. |
| `sort` | string | no | Sort order for the comments response. Example: `desc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comments": [
        {}
      ],
      "limit": 1,
      "numberComments": "string",
      "numberRanges": 1,
      "range": 1,
      "sort": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comments` | array<object> | The list of Quentn comments for the contact. |
| `limit` | number | The page size returned by Quentn. |
| `numberComments` | string | The total number of comments available for the contact. |
| `numberRanges` | number | The total number of available ranges returned by Quentn. |
| `range` | number | The current pagination offset returned by Quentn. |
| `sort` | string | The sort direction applied by Quentn. |

## Native endpoint

Through the native Quentn API, this operation is `GET /contact/:contact_id/comments` (base URL `https://tbg6y3.us-1.quentn.com/public/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contact-comments.md) for the provider-specific parameters and requirements.

