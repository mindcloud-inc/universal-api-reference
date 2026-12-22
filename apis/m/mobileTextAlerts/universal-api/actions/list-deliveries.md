# Mobile Text Alerts: List Deliveries

Retrieves message deliveries from Mobile Text Alerts.

```
POST https://connect.mindcloud.co/v2/universal/apps/mobileTextAlerts/actions/list-deliveries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mobile Text Alerts `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mobileTextAlerts/actions/list-deliveries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mobileTextAlerts/actions/list-deliveries/run', {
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
| `page` | number | no | Page number to retrieve. |
| `pageSize` | number | no | Number of results per page. |
| `query` | string | no | Search by subscriber name, number, or email. |
| `status` | string | no | Filter by delivery status. |
| `startDate` | string | no | Filter deliveries on or after YYYY-MM-DD. |
| `endDate` | string | no | Filter deliveries on or before YYYY-MM-DD. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Delivery results page returned by Mobile Text Alerts. |
| `message` | string | Optional API response message. |

## Native endpoint

Through the native Mobile Text Alerts API, this operation is `GET /deliveries` (base URL `https://api.mobile-text-alerts.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-deliveries.md) for the provider-specific parameters and requirements.

