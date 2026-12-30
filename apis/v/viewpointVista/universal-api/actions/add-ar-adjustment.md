# Viewpoint Vista: Add AR Adjustment



```
POST https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/add-ar-adjustment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viewpoint Vista `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/add-ar-adjustment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "co": 1,
    "mth": "2026-12-01",
    "BatchId": 1,
    "TransDate": "string",
    "Invoice": "string",
    "AppliedMth": "string",
    "AppliedTrans": 1,
    "LineItems[]": [
      "string"
    ],
    "LineItems[].LineType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/add-ar-adjustment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "co": 1,
      "mth": "2026-12-01",
      "BatchId": 1,
      "TransDate": "string",
      "Invoice": "string",
      "AppliedMth": "string",
      "AppliedTrans": 1,
      "LineItems[]": ["string"],
      "LineItems[].LineType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `co` | number | yes | Vista AR company. |
| `mth` | string | yes | Posting month of the AR batch. Format: YYYY-MM-01. Example: `2026-12-01`. |
| `BatchId` | number | yes | AR invoice batch ID. Key to ar/batches(Co, Mth, BatchId). |
| `TransDate` | string | yes | Adjustment transaction date. Format: YYYY-MM-DD. |
| `Invoice` | string | yes | Number of the original invoice being adjusted (max 10 characters). |
| `AppliedMth` | string | yes | Month of the original invoice transaction. Format: YYYY-MM-01. |
| `AppliedTrans` | number | yes | ARTrans of the original invoice transaction. |
| `Description` | string | no | Header description. |
| `Notes` | string | no | Optional notes. |
| `LineItems[]` | array | yes | Adjustment lines. At least one is required. |
| `LineItems[].ARLine` | number | no | Line number on the original invoice. |
| `LineItems[].LineType` | string | yes | Line type (for example O or C). |
| `LineItems[].Description` | string | no | Line description. |
| `LineItems[].GLAcct` | string | no | GL account for the line. |
| `LineItems[].__BaseAmount` | string | no | Adjustment amount for the line, as a decimal string. |
| `__custom_fields` | object | no | User-defined values to set on the batch transaction header. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Viewpoint Vista API returns.

## Native endpoint

Through the native Viewpoint Vista API, this operation is `POST v1/direct/subscribers/{{credentials.subscriberCode}}/vista/ar/2/data/batch_entries/actions/add_adjustment` (base URL `https://api.xchange.trimble.com/connect/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-ar-adjustment.md) for the provider-specific parameters and requirements.

