# Campaign Monitor: Get List Details

Retrieves details for a Campaign Monitor list.

```
POST https://connect.mindcloud.co/v2/universal/apps/campaignMonitor/actions/get-list-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Campaign Monitor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campaignMonitor/actions/get-list-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/campaignMonitor/actions/get-list-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes | Campaign Monitor list identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "confirmationSuccessPage": "string",
      "confirmedOptIn": true,
      "listId": "string",
      "title": "string",
      "unsubscribePage": "string",
      "unsubscribeSetting": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `confirmationSuccessPage` | string | URL used after confirmation succeeds. |
| `confirmedOptIn` | boolean | Whether the list requires confirmed opt-in. |
| `listId` | string | Campaign Monitor list identifier. |
| `title` | string | Campaign Monitor list title. |
| `unsubscribePage` | string | URL for the list unsubscribe page. |
| `unsubscribeSetting` | string | Campaign Monitor unsubscribe behavior for the list. |

## Native endpoint

Through the native Campaign Monitor API, this operation is `GET /lists/:listId.json` (base URL `https://api.createsend.com/api/v3.3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-list-details.md) for the provider-specific parameters and requirements.

