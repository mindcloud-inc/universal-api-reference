# Salesforce: Get Deleted Quote Line Items



```
POST https://connect.mindcloud.co/v2/universal/apps/salesForce/actions/get-deleted-quote-line-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Salesforce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesForce/actions/get-deleted-quote-line-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "start": "2026-11-01T00:00:00Z",
    "end": "2026-11-01T00:00:00Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesForce/actions/get-deleted-quote-line-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "start": "2026-11-01T00:00:00Z",
      "end": "2026-11-01T00:00:00Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start` | date | yes | UTC timestamp. Salesforce ignores seconds and only retains recent deletion coverage (up to 15 days). Example: `2026-11-01T00:00:00Z`. |
| `end` | date | yes | UTC timestamp. Salesforce ignores seconds and only retains recent deletion coverage (up to 15 days). Example: `2026-11-01T00:00:00Z`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deletedRecords": [
        {
          "id": "string",
          "deletedDate": "string"
        }
      ],
      "earliestDateAvailable": "string",
      "latestDateCovered": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deletedRecords` | array<object> | Provisional documentation-based field; runtime confirmation pending. |
| `deletedRecords[].id` | string | Provisional documentation-based field; runtime confirmation pending. |
| `deletedRecords[].deletedDate` | string | Provisional documentation-based field; runtime confirmation pending. |
| `earliestDateAvailable` | string | Provisional documentation-based field; runtime confirmation pending. |
| `latestDateCovered` | string | Provisional documentation-based field; runtime confirmation pending. |

## Native endpoint

Through the native Salesforce API, this operation is `GET /services/data/v61.0/sobjects/QuoteLineItem/deleted/` (base URL `https://{{credentials.companyDomainName}}.my.salesforce.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-deleted-quote-line-items.md) for the provider-specific parameters and requirements.

