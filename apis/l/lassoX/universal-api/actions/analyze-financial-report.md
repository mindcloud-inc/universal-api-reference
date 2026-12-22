# Lasso X: Analyze Financial Report

Retrieves a financial report analysis from Lasso X.

```
POST https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/analyze-financial-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lasso X `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/analyze-financial-report/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lassoX/actions/analyze-financial-report/run', {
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
      "lassoId": "string",
      "latestReport": {
        "assets": {
          "value": 1
        },
        "cvr": 1,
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
        }
      },
      "sections": {
        "balanceogkapitalforhold": "string",
        "branchestatistik": "string",
        "konklusion": "string",
        "likviditet": "string",
        "resultat": "string",
        "sprgsml": "string"
      },
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `lassoId` | string |  |
| `latestReport.assets.value` | number |  |
| `latestReport.cvr` | number |  |
| `latestReport.equity.value` | number |  |
| `latestReport.period.from` | date |  |
| `latestReport.period.to` | date |  |
| `latestReport.publicationTime` | date |  |
| `latestReport.reportType` | string |  |
| `latestReport.reportUrl` | string |  |
| `latestReport.reportYear` | number |  |
| `latestReport.result.value` | number |  |
| `sections.balanceogkapitalforhold` | string |  |
| `sections.branchestatistik` | string |  |
| `sections.konklusion` | string |  |
| `sections.likviditet` | string |  |
| `sections.resultat` | string |  |
| `sections.sprgsml` | string |  |
| `text` | string |  |

## Native endpoint

Through the native Lasso X API, this operation is `POST /modules/reportanalysis/:lassoId` (base URL `https://api.lassox.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/analyze-financial-report.md) for the provider-specific parameters and requirements.

