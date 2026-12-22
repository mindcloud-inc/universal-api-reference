# Routee: Get a list of available domains

Retrieves a list of available domains from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-a-list-of-available-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-a-list-of-available-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/get-a-list-of-available-domains/run', {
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
| `domains[]` | array<object> | no | Array of the domain object |
| `name` | string | no | The domain name |
| `available` | boolean | no | Whether the domain is available for use or not. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domains": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domains[]` | array<object> |  |
| `domains[].available` | boolean |  |
| `domains[].name` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /shorten/domains` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-list-of-available-domains.md) for the provider-specific parameters and requirements.

