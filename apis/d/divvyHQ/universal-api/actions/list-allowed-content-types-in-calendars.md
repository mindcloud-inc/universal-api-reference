# DivvyHQ: List Allowed Content Types In Calendars



```
POST https://connect.mindcloud.co/v2/universal/apps/divvyHQ/actions/list-allowed-content-types-in-calendars/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DivvyHQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/divvyHQ/actions/list-allowed-content-types-in-calendars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/divvyHQ/actions/list-allowed-content-types-in-calendars/run', {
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
      "calendar": 1,
      "contentType": {},
      "enabled": true,
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calendar` | number | The linked calendar id. |
| `contentType` | object | The nested content type definition. |
| `enabled` | boolean | Whether the content type is enabled. |
| `id` | number | The allowed content type row id. |

## Native endpoint

Through the native DivvyHQ API, this operation is `GET /allowedctypeincalendars/` (base URL `https://app.divvyhq.com/api/2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-allowed-content-types-in-calendars.md) for the provider-specific parameters and requirements.

