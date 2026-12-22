# Realcrux: Get Mail List



```
POST https://connect.mindcloud.co/v2/universal/apps/realcrux/actions/get-mail-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Realcrux `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/realcrux/actions/get-mail-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/realcrux/actions/get-mail-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | UID of the Sendcrux mail list to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact": {},
      "list": {},
      "statistics": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact` | object | List contact profile data. |
| `list` | object | Requested Realcrux mail list, including its custom field definitions. |
| `statistics` | object | Aggregate statistics for the mail list. |

## Native endpoint

Through the native Realcrux API, this operation is `GET lists/:uid` (base URL `https://sendcrux.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-mail-list.md) for the provider-specific parameters and requirements.

