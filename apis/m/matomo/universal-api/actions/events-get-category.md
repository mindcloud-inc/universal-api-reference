# Matomo: Get Event Categories



```
POST https://connect.mindcloud.co/v2/universal/apps/matomo/actions/events-get-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Matomo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/matomo/actions/events-get-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idSite": "1",
    "period": "day",
    "date": "yesterday"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/matomo/actions/events-get-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idSite": "1",
      "period": "day",
      "date": "yesterday"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idSite` | number | yes | Matomo API parameter. Default: `1`. |
| `period` | string | yes | Matomo API parameter. Default: `day`. |
| `date` | string | yes | Matomo API parameter. Default: `yesterday`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `segment` | string | no | Matomo API parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avg_event_value": 1,
      "label": "string",
      "max_event_value": 1,
      "min_event_value": 1,
      "nb_events": 1,
      "nb_events_with_value": 1,
      "nb_uniq_visitors": 1,
      "nb_visits": 1,
      "sum_event_value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avg_event_value` | number | Matomo metric avg_event_value |
| `label` | string | Event Category |
| `max_event_value` | number | Matomo metric max_event_value |
| `min_event_value` | number | Matomo metric min_event_value |
| `nb_events` | number | Matomo metric nb_events |
| `nb_events_with_value` | number | Matomo metric nb_events_with_value |
| `nb_uniq_visitors` | number | Matomo metric nb_uniq_visitors |
| `nb_visits` | number | Matomo metric nb_visits |
| `sum_event_value` | number | Matomo metric sum_event_value |

## Native endpoint

Through the native Matomo API, this operation is `POST /index.php` (base URL `https://mindcloud.matomo.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/events-get-category.md) for the provider-specific parameters and requirements.

