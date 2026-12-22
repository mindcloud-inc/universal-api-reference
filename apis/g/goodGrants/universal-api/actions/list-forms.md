# Good Grants: List forms

Retrieves forms from Good Grants.

```
POST https://connect.mindcloud.co/v2/universal/apps/goodGrants/actions/list-forms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Good Grants `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodGrants/actions/list-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goodGrants/actions/list-forms/run', {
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
      "callToAction": "string",
      "chapterOption": "string",
      "contentBlock": {},
      "created": "2026-05-07T12:00:00.000Z",
      "name": {},
      "season": {},
      "slug": "string",
      "type": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callToAction` | string |  |
| `chapterOption` | string |  |
| `contentBlock` | object |  |
| `created` | date |  |
| `name` | object |  |
| `season` | object |  |
| `slug` | string |  |
| `type` | string |  |
| `updated` | date |  |

## Native endpoint

Through the native Good Grants API, this operation is `GET form` (base URL `https://api.cr4ce.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-forms.md) for the provider-specific parameters and requirements.

