# Mixpanel: Export Events

Retrieves raw events from Mixpanel.

```
POST https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/export-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mixpanel `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/export-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromDate": "string",
    "toDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mixpanel/actions/export-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromDate": "string",
      "toDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fromDate` | string | yes | Inclusive start date in YYYY-MM-DD format. |
| `toDate` | string | yes | Inclusive end date in YYYY-MM-DD format. |
| `limit` | number | no | Optional maximum number of events to return; cannot exceed 100000. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `event` | string | no | Optional JSON-encoded array of event names to export. |
| `where` | string | no | Optional Mixpanel expression used to filter exported events. |
| `projectId` | number | no | Required if using service account authentication for this request. |
| `timeInMs` | boolean | no | Return timestamps in milliseconds when true. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | string | Raw line-delimited event export output or termination text returned by Mixpanel. |

## Native endpoint

Through the native Mixpanel API, this operation is `GET https://data.mixpanel.com/api/2.0/export` (base URL `https://mixpanel.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-events.md) for the provider-specific parameters and requirements.

