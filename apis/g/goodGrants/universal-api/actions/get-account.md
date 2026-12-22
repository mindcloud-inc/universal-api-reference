# Good Grants: Get account

Retrieves account details from Good Grants.

```
POST https://connect.mindcloud.co/v2/universal/apps/goodGrants/actions/get-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Good Grants `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodGrants/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goodGrants/actions/get-account/run', {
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
      "created": "2026-05-07T12:00:00.000Z",
      "domains": [
        "string"
      ],
      "globalId": "string",
      "languages": [
        {}
      ],
      "name": "Ava Chen",
      "owner": {},
      "product": "string",
      "region": "string",
      "slug": "string",
      "timezone": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date |  |
| `domains` | array<string> |  |
| `globalId` | string |  |
| `languages` | array<object> |  |
| `name` | string |  |
| `owner` | object |  |
| `product` | string |  |
| `region` | string |  |
| `slug` | string |  |
| `timezone` | string |  |
| `updated` | date |  |

## Native endpoint

Through the native Good Grants API, this operation is `GET account` (base URL `https://api.cr4ce.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account.md) for the provider-specific parameters and requirements.

