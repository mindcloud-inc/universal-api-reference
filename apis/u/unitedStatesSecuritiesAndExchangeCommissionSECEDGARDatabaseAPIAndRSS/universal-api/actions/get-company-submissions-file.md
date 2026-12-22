# United States Securities and Exchange Commission (SEC) EDGAR Database: Get Company Submissions File

Retrieves a company submissions file from SEC EDGAR.

```
POST https://connect.mindcloud.co/v2/universal/apps/unitedStatesSecuritiesAndExchangeCommissionSECEDGARDatabaseAPIAndRSS/actions/get-company-submissions-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a United States Securities and Exchange Commission (SEC) EDGAR Database `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unitedStatesSecuritiesAndExchangeCommissionSECEDGARDatabaseAPIAndRSS/actions/get-company-submissions-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileName": "CIK0000320193-submissions-001.json"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unitedStatesSecuritiesAndExchangeCommissionSECEDGARDatabaseAPIAndRSS/actions/get-company-submissions-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileName": "CIK0000320193-submissions-001.json"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileName` | string | yes | Submissions file name returned in filings.files, such as CIK0000320193-submissions-001.json. Example: `CIK0000320193-submissions-001.json`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acceptanceDateTime": [
        "string"
      ],
      "accessionNumber": [
        "string"
      ],
      "act": [
        "string"
      ],
      "fileNumber": [
        "string"
      ],
      "filingDate": [
        "2026-05-07T12:00:00.000Z"
      ],
      "filmNumber": [
        "string"
      ],
      "form": [
        "string"
      ],
      "isInlineXBRL": [
        1
      ],
      "isXBRL": [
        1
      ],
      "items": [
        "string"
      ],
      "primaryDocDescription": [
        "string"
      ],
      "primaryDocument": [
        "string"
      ],
      "reportDate": [
        "2026-05-07T12:00:00.000Z"
      ],
      "size": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acceptanceDateTime` | array<string> | SEC acceptance timestamps. |
| `accessionNumber` | array<string> | Filing accession numbers. |
| `act` | array<string> | SEC act codes. |
| `fileNumber` | array<string> | SEC file numbers. |
| `filingDate` | array<date> | Filing dates. |
| `filmNumber` | array<string> | SEC film numbers. |
| `form` | array<string> | SEC form types. |
| `isInlineXBRL` | array<number> | SEC inline XBRL indicator values. |
| `isXBRL` | array<number> | SEC XBRL indicator values. |
| `items` | array<string> | Reported item codes. |
| `primaryDocDescription` | array<string> | Primary filing document descriptions. |
| `primaryDocument` | array<string> | Primary filing document names. |
| `reportDate` | array<date> | Report dates. |
| `size` | array<number> | Filing sizes in bytes. |

## Native endpoint

Through the native United States Securities and Exchange Commission (SEC) EDGAR Database API, this operation is `GET https://data.sec.gov/submissions/[:fileName]` (base URL `https://www.sec.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-submissions-file.md) for the provider-specific parameters and requirements.

