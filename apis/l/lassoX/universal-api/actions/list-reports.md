# Lasso X: List Reports

Retrieves reports for a CVR entity from Lasso X.

```
POST https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-reports/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lasso X `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lasso_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/list-reports/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lasso_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lasso_id` | string | yes | Lasso ID, for example CVR-1-34580820. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "assets": {
            "unit": "string",
            "value": 1
          },
          "currencies": [
            "string"
          ],
          "cvr": 1,
          "documents": [
            {
              "mimeType": "string",
              "type": "string",
              "url": "https://example.com"
            }
          ],
          "equity": {
            "value": 1
          },
          "period": {
            "from": "2026-05-07T12:00:00.000Z",
            "to": "2026-05-07T12:00:00.000Z"
          },
          "publicationTime": "2026-05-07T12:00:00.000Z",
          "reportType": "string",
          "reportUrl": "https://example.com",
          "reportYear": 1,
          "result": {
            "value": 1
          },
          "revenue": {
            "value": 1
          },
          "xbrlUrl": "https://example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[].assets.unit` | string |  |
| `[].assets.value` | number |  |
| `[].currencies[]` | string |  |
| `[].cvr` | number |  |
| `[].documents[].mimeType` | string |  |
| `[].documents[].type` | string |  |
| `[].documents[].url` | string |  |
| `[].equity.value` | number |  |
| `[].period.from` | date |  |
| `[].period.to` | date |  |
| `[].publicationTime` | date |  |
| `[].reportType` | string |  |
| `[].reportUrl` | string |  |
| `[].reportYear` | number |  |
| `[].result.value` | number |  |
| `[].revenue.value` | number |  |
| `[].xbrlUrl` | string |  |

## Native endpoint

Through the native Lasso X API, this operation is `GET /:lassoId/reports` (base URL `https://api.lassox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-reports.md) for the provider-specific parameters and requirements.

