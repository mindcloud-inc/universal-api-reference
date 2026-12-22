# Matomo: Get Actions - Main metrics



```
POST https://connect.mindcloud.co/v2/universal/apps/matomo/actions/actions-get/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Matomo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/matomo/actions/actions-get/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/matomo/actions/actions-get/run', {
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
      "hits": 1,
      "nb_downloads": 1,
      "nb_keywords": 1,
      "nb_outlinks": 1,
      "nb_pageviews": 1,
      "nb_searches": 1,
      "nb_uniq_downloads": 1,
      "nb_uniq_outlinks": 1,
      "nb_uniq_pageviews": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avg_time_generation` | number | Matomo metric avg_time_generation |
| `hits` | number | Matomo metric hits |
| `nb_downloads` | number | Matomo metric nb_downloads |
| `nb_keywords` | number | Matomo metric nb_keywords |
| `nb_outlinks` | number | Matomo metric nb_outlinks |
| `nb_pageviews` | number | Matomo metric nb_pageviews |
| `nb_searches` | number | Matomo metric nb_searches |
| `nb_uniq_downloads` | number | Matomo metric nb_uniq_downloads |
| `nb_uniq_outlinks` | number | Matomo metric nb_uniq_outlinks |
| `nb_uniq_pageviews` | number | Matomo metric nb_uniq_pageviews |

## Native endpoint

Through the native Matomo API, this operation is `POST /index.php` (base URL `https://mindcloud.matomo.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/actions-get.md) for the provider-specific parameters and requirements.

