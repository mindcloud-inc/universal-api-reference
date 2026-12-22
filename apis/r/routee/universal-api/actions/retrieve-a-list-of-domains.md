# Routee: Retrieve a list of domains

Retrieves a list of domains from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-a-list-of-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-a-list-of-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-a-list-of-domains/run', {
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
      "accountId": "string",
      "dkimKey": "string",
      "name": "Ava Chen",
      "selector": "string",
      "senders": [
        [
          {}
        ]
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
| `accountId` | string |  |
| `dkimKey` | string |  |
| `name` | string |  |
| `selector` | string |  |
| `senders[]` | array<object> |  |
| `senders[].name` | string |  |
| `senders[].status` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /email-senders/domain` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-a-list-of-domains.md) for the provider-specific parameters and requirements.

