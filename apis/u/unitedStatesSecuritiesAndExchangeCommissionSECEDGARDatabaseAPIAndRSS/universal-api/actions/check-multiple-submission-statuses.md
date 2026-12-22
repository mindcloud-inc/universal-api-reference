# United States Securities and Exchange Commission (SEC) EDGAR Database: Check Multiple Submission Statuses

Retrieves statuses for multiple EDGAR submissions.

```
POST https://connect.mindcloud.co/v2/universal/apps/unitedStatesSecuritiesAndExchangeCommissionSECEDGARDatabaseAPIAndRSS/actions/check-multiple-submission-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a United States Securities and Exchange Commission (SEC) EDGAR Database `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unitedStatesSecuritiesAndExchangeCommissionSECEDGARDatabaseAPIAndRSS/actions/check-multiple-submission-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accessionNumbers[]": "0000000000-26-000001"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unitedStatesSecuritiesAndExchangeCommissionSECEDGARDatabaseAPIAndRSS/actions/check-multiple-submission-statuses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accessionNumbers[]": "0000000000-26-000001"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accessionNumbers[]` | array<string> | yes | Up to 25 EDGAR accession numbers to check. Example: `0000000000-26-000001`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "locator": "string",
      "messages": [
        {}
      ],
      "responses": [
        {}
      ],
      "tracking": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `locator` | string | Short locator string for SEC support. |
| `messages` | array<object> | EDGAR response messages. |
| `responses` | array<object> | Submission status records for the requested accession numbers. |
| `tracking` | string | Universal tracking identifier for the EDGAR API request. |

## Native endpoint

Through the native United States Securities and Exchange Commission (SEC) EDGAR Database API, this operation is `POST https://api.edgarfiling.sec.gov/submission/status` (base URL `https://www.sec.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-multiple-submission-statuses.md) for the provider-specific parameters and requirements.

