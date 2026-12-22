# openFDA Drug: Count Drug Adverse Event Records

Counts drug adverse event records in openFDA Drug by field.

```
POST https://connect.mindcloud.co/v2/universal/apps/openFDADrug/actions/count-drug-adverse-event-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a openFDA Drug `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openFDADrug/actions/count-drug-adverse-event-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "count": "patient.drug.medicinalproduct.exact"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openFDADrug/actions/count-drug-adverse-event-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "count": "patient.drug.medicinalproduct.exact"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `count` | string | yes | Field to count by. Use .exact for exact phrase buckets when OpenFDA requires it. Default: `patient.drug.medicinalproduct.exact`. |
| `search` | string | no | Optional OpenFDA search expression to filter records before counting. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results` | array<object> | OpenFDA count buckets with term and count values. |

## Native endpoint

Through the native openFDA Drug API, this operation is `GET /drug/event.json` (base URL `https://api.fda.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/count-drug-adverse-event-records.md) for the provider-specific parameters and requirements.

