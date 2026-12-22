# Dealfront: List Accounts

Retrieves accounts from Dealfront.

```
POST https://connect.mindcloud.co/v2/universal/apps/dealfront/actions/list-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dealfront `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dealfront/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dealfront/actions/list-accounts/run', {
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
      "attributes": {
        "name": "Ava Chen",
        "onTrial": true,
        "subscription": "string",
        "subscriptionAddons": [
          "string"
        ],
        "timezone": "string",
        "websiteTrackingStatus": "string"
      },
      "id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.name` | string |  |
| `attributes.onTrial` | boolean |  |
| `attributes.subscription` | string |  |
| `attributes.subscriptionAddons[]` | string |  |
| `attributes.timezone` | string |  |
| `attributes.websiteTrackingStatus` | string |  |
| `id` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Dealfront API, this operation is `GET /accounts` (base URL `https://api.leadfeeder.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-accounts.md) for the provider-specific parameters and requirements.

