# Calibre: List Site Metrics

Retrieves timeseries metrics for a site from Calibre.

```
POST https://connect.mindcloud.co/v2/universal/apps/calibre/actions/list-site-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calibre `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calibre/actions/list-site-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.site": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calibre/actions/list-site-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.site": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.site` | string | yes | Site slug, found in site settings. |
| `variables.measurement` | string | no | Metric tag to retrieve for the site. Default: `largestContentfulPaint`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "organisation": {
        "site": {
          "latestMetrics": {
            "data": [
              {
                "change": 1,
                "current": 1,
                "currentGrading": "string",
                "difference": 1,
                "measurement": "string",
                "page": "string",
                "previous": 1,
                "profile": "string"
              }
            ]
          }
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `organisation.site.latestMetrics.data[].change` | number |  |
| `organisation.site.latestMetrics.data[].current` | number |  |
| `organisation.site.latestMetrics.data[].currentGrading` | string |  |
| `organisation.site.latestMetrics.data[].difference` | number |  |
| `organisation.site.latestMetrics.data[].measurement` | string |  |
| `organisation.site.latestMetrics.data[].page` | string |  |
| `organisation.site.latestMetrics.data[].previous` | number |  |
| `organisation.site.latestMetrics.data[].profile` | string |  |

## Native endpoint

Through the native Calibre API, this operation is `POST /graphql` (base URL `https://api.calibreapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-site-metrics.md) for the provider-specific parameters and requirements.

