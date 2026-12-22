# Matomo: Get Page Titles Following a Site Search



```
POST https://connect.mindcloud.co/v2/universal/apps/matomo/actions/actions-get-page-titles-following-site-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Matomo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/matomo/actions/actions-get-page-titles-following-site-search/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/matomo/actions/actions-get-page-titles-following-site-search/run', {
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
      "exit_rate": 1,
      "label": "string",
      "nb_hits": 1,
      "nb_hits_following_search": 1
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
| `exit_rate` | number | Matomo metric exit_rate |
| `label` | string | Destination Page |
| `nb_hits` | number | Matomo metric nb_hits |
| `nb_hits_following_search` | number | Matomo metric nb_hits_following_search |

## Native endpoint

Through the native Matomo API, this operation is `POST /index.php` (base URL `https://mindcloud.matomo.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/actions-get-page-titles-following-site-search.md) for the provider-specific parameters and requirements.

