# HubSpot: Get Subscription by ID



```
POST https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/get-subscription-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HubSpot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/get-subscription-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriptionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hubspotApp/actions/get-subscription-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriptionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscriptionId` | string | yes | The unique ID of the subscription to retrieve. |
| `properties[]` | array<string> | no | Subscription properties to return in the response. |
| `propertiesWithHistory[]` | array<string> | no | Subscription properties to return with value history. |
| `associations` | string | no | Associated object types to include as associated IDs. |
| `archived` | boolean | no | Whether to return archived subscription records. |
| `idProperty` | string | no | The unique property to use for subscriptionId instead of the default record ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "properties": {},
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the subscription is archived. |
| `createdAt` | date | The timestamp when the subscription was created. |
| `id` | string | The unique ID of the subscription. |
| `properties` | object | Key-value pairs representing the subscription properties. |
| `updatedAt` | date | The timestamp when the subscription was last updated. |
| `url` | string | The API URL for the subscription record when returned by HubSpot. |

## Native endpoint

Through the native HubSpot API, this operation is `GET crm/v3/objects/subscriptions/:subscriptionId` (base URL `https://api.hubapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-subscription-by-id.md) for the provider-specific parameters and requirements.

