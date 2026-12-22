# Lasso X: List Report Delta

Retrieves changed reports from Lasso X since a given date.

```
POST https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-report-delta/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lasso X `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-report-delta/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "since": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-report-delta/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "since": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `since` | date | yes | Start date for delta search, e.g. 2021-02-01. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `max` | date | no | Maximum date for delta search. |
| `page_size` | number | no | Number of results to return. |
| `metadata_only` | boolean | no | Return only report metadata. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "continuationToken": "string",
      "hasNextPage": true,
      "page": 1,
      "pageSize": 1,
      "results": [
        {
          "cvr": 1,
          "documents": [
            {
              "mimeType": "string",
              "url": "https://example.com"
            }
          ],
          "period": {
            "from": "2026-05-07T12:00:00.000Z",
            "to": "2026-05-07T12:00:00.000Z"
          },
          "publicationTime": "2026-05-07T12:00:00.000Z",
          "reportType": "string",
          "reportUrl": "https://example.com",
          "reportYear": 1,
          "xbrlUrl": "https://example.com"
        }
      ],
      "resultsFound": 1,
      "resultsReturned": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `continuationToken` | string |  |
| `hasNextPage` | boolean |  |
| `page` | number |  |
| `pageSize` | number |  |
| `results[].cvr` | number |  |
| `results[].documents[].mimeType` | string |  |
| `results[].documents[].url` | string |  |
| `results[].period.from` | date |  |
| `results[].period.to` | date |  |
| `results[].publicationTime` | date |  |
| `results[].reportType` | string |  |
| `results[].reportUrl` | string |  |
| `results[].reportYear` | number |  |
| `results[].xbrlUrl` | string |  |
| `resultsFound` | number |  |
| `resultsReturned` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native Lasso X API, this operation is `GET /data/cvr/reports/delta` (base URL `https://api.lassox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-report-delta.md) for the provider-specific parameters and requirements.

