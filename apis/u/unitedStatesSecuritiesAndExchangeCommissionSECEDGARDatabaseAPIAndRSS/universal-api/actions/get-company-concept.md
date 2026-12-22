# United States Securities and Exchange Commission (SEC) EDGAR Database: Get Company Concept

Retrieves company concept facts from SEC EDGAR.

```
POST https://connect.mindcloud.co/v2/universal/apps/unitedStatesSecuritiesAndExchangeCommissionSECEDGARDatabaseAPIAndRSS/actions/get-company-concept/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a United States Securities and Exchange Commission (SEC) EDGAR Database `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unitedStatesSecuritiesAndExchangeCommissionSECEDGARDatabaseAPIAndRSS/actions/get-company-concept/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cik": "0000320193",
    "taxonomy": "us-gaap",
    "tag": "AccountsPayableCurrent"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unitedStatesSecuritiesAndExchangeCommissionSECEDGARDatabaseAPIAndRSS/actions/get-company-concept/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cik": "0000320193",
      "taxonomy": "us-gaap",
      "tag": "AccountsPayableCurrent"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cik` | string | yes | Zero-padded 10-digit Central Index Key. Example: `0000320193`. |
| `taxonomy` | string | yes | Taxonomy namespace, such as us-gaap, ifrs-full, dei, or srt. Example: `us-gaap`. |
| `tag` | string | yes | Taxonomy tag, such as AccountsPayableCurrent. Example: `AccountsPayableCurrent`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cik": 1,
      "description": "string",
      "entityName": "Ava Chen",
      "label": "string",
      "tag": "string",
      "taxonomy": "string",
      "units": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cik` | number | Central Index Key as returned by SEC. |
| `description` | string | Concept description. |
| `entityName` | string | Registrant name. |
| `label` | string | Concept label. |
| `tag` | string | Taxonomy tag. |
| `taxonomy` | string | Taxonomy namespace. |
| `units` | object | Fact arrays grouped by unit. |

## Native endpoint

Through the native United States Securities and Exchange Commission (SEC) EDGAR Database API, this operation is `GET https://data.sec.gov/api/xbrl/companyconcept/CIK[:cik]/[:taxonomy]/[:tag].json` (base URL `https://www.sec.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-concept.md) for the provider-specific parameters and requirements.

