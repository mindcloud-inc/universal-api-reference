# Lnk.Bio: List Lnk Groups

Retrieves Lnk groups from Lnk.Bio.

```
POST https://connect.mindcloud.co/v2/universal/apps/lnkBio/actions/list-lnk-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lnk.Bio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lnkBio/actions/list-lnk-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lnkBio/actions/list-lnk-groups/run', {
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
      "errors": [
        "string"
      ],
      "info": {
        "groups": [
          {}
        ]
      },
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errors` | array<string> | Errors returned by the Lnk.Bio API. |
| `info.groups` | array<object> | The groups available on the authenticated Lnk.Bio account. |
| `status` | boolean | Whether the list Groups request succeeded. |

## Native endpoint

Through the native Lnk.Bio API, this operation is `GET /group/list` (base URL `https://lnk.bio/oauth/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-lnk-groups.md) for the provider-specific parameters and requirements.

