# Matomo: Get Entry page titles



```
POST https://connect.mindcloud.co/v2/universal/apps/matomo/actions/actions-get-entry-page-titles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Matomo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/matomo/actions/actions-get-entry-page-titles/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/matomo/actions/actions-get-entry-page-titles/run', {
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
      "avg_time_generation": 1,
      "avg_time_on_page": 1,
      "bounce_rate": 1,
      "conversion_rate": 1,
      "entry_bounce_count": 1,
      "entry_nb_visits": 1,
      "exit_rate": 1,
      "label": "string",
      "nb_conversions": 1,
      "nb_conversions_entry": 1,
      "nb_conversions_entry_rate": 1,
      "revenue_entry": 1,
      "revenue_per_entry": 1,
      "revenue_per_visit": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avg_time_generation` | number | Matomo metric avg_time_generation |
| `avg_time_on_page` | number | Matomo metric avg_time_on_page |
| `bounce_rate` | number | Matomo metric bounce_rate |
| `conversion_rate` | number | Matomo metric conversion_rate |
| `entry_bounce_count` | number | Matomo metric entry_bounce_count |
| `entry_nb_visits` | number | Matomo metric entry_nb_visits |
| `exit_rate` | number | Matomo metric exit_rate |
| `label` | string | Entry Page title |
| `nb_conversions` | number | Matomo metric nb_conversions |
| `nb_conversions_entry` | number | Matomo metric nb_conversions_entry |
| `nb_conversions_entry_rate` | number | Matomo metric nb_conversions_entry_rate |
| `revenue_entry` | number | Matomo metric revenue_entry |
| `revenue_per_entry` | number | Matomo metric revenue_per_entry |
| `revenue_per_visit` | number | Matomo metric revenue_per_visit |

## Native endpoint

Through the native Matomo API, this operation is `POST /index.php` (base URL `https://mindcloud.matomo.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/actions-get-entry-page-titles.md) for the provider-specific parameters and requirements.

