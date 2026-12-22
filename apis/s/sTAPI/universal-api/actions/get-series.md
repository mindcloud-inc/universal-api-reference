# STAPI: Get Series



```
POST https://connect.mindcloud.co/v2/universal/apps/sTAPI/actions/get-series/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a STAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sTAPI/actions/get-series/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sTAPI/actions/get-series/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | Series unique ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "series": {
        "abbreviation": "string",
        "episodesCount": 1,
        "productionEndYear": 1,
        "productionStartYear": 1,
        "title": "string",
        "uid": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `series` | object |  |
| `series.abbreviation` | string |  |
| `series.episodesCount` | number |  |
| `series.productionEndYear` | number |  |
| `series.productionStartYear` | number |  |
| `series.title` | string |  |
| `series.uid` | string |  |

## Native endpoint

Through the native STAPI API, this operation is `GET /v1/rest/series` (base URL `https://stapi.co/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-series.md) for the provider-specific parameters and requirements.

