# Sendloop: Get List



```
POST https://connect.mindcloud.co/v2/universal/apps/sendloop/actions/get-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sendloop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendloop/actions/get-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendloop/actions/get-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | number | yes | ID of the target subscriber list |
| `getCustomFields` | number | no | Set to 1 to include the list's created custom fields Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdOn": "2026-05-07T12:00:00.000Z",
      "listID": 1,
      "name": "Ava Chen",
      "subscriptionFormURL": "https://example.com",
      "unsubscriptionFormURL": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdOn` | date |  |
| `listID` | number |  |
| `name` | string |  |
| `subscriptionFormURL` | string |  |
| `unsubscriptionFormURL` | string |  |

## Native endpoint

Through the native Sendloop API, this operation is `POST /list.get/json` (base URL `https://{{credentials.subdomain}}.sendloop.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-list.md) for the provider-specific parameters and requirements.

