# PagePixels: List All Change Notifications



```
POST https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/list-all-change-notifications/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PagePixels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/list-all-change-notifications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/list-all-change-notifications/run', {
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
| `page` | number | no | The result page to retrieve. |
| `limit` | number | no | The number of records to retrieve. |
| `after` | number | no | Only include records created after this unix timestamp. |
| `before` | number | no | Only include records created before this unix timestamp. |
| `order` | string | no | Sort order, either ASC or DESC. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "config": {},
      "id": "string",
      "previousValue": "string",
      "retrievedValue": "string",
      "screenshotConfigurationId": "string",
      "sentAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `config` | object | The change notification rule configuration returned by PagePixels. |
| `id` | string | The unique identifier for the change notification record. |
| `previousValue` | string | The previously captured selector value before the detected change. |
| `retrievedValue` | string | The newly captured selector value that triggered the notification. |
| `screenshotConfigurationId` | string | The screenshot configuration ID that produced the notification. |
| `sentAt` | string | The timestamp when PagePixels sent the notification webhook. |

## Native endpoint

Through the native PagePixels API, this operation is `GET /change_notifications` (base URL `https://api.pagepixels.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-change-notifications.md) for the provider-specific parameters and requirements.

