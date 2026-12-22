# OneSignal: Export Audience Activity CSV

Exports audience activity as CSV from OneSignal.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneSignal/actions/export-audience-activity-csv/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneSignal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneSignal/actions/export-audience-activity-csv/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneSignal/actions/export-audience-activity-csv/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `messageId` | string | yes | The identifier of the message in UUID v4 format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "csvFileUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `csvFileUrl` | string | The download URL for the generated audience activity CSV export. |

## Native endpoint

Through the native OneSignal API, this operation is `POST /notifications/:message_id/export_events` (base URL `https://api.onesignal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-audience-activity-csv.md) for the provider-specific parameters and requirements.

