# ClinicalTrials.gov: Get Study



```
POST https://connect.mindcloud.co/v2/universal/apps/clinicalTrialsgov/actions/get-study/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClinicalTrials.gov `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clinicalTrialsgov/actions/get-study/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "nctId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clinicalTrialsgov/actions/get-study/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "nctId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields` | string | no | Return only selected fields. |
| `nctId` | string | yes | ClinicalTrials.gov study identifier such as NCT06100835. |
| `markupFormat` | string | no | Preferred format for markup fields. One of: `0`, `1`. |
| `format` | string | no | Response format. One of: `0`, `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "derivedSection": {},
      "hasResults": true,
      "protocolSection": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `derivedSection` | object | Derived browse and metadata fields. |
| `hasResults` | boolean | Whether the study has posted results. |
| `protocolSection` | object | Primary protocol details for the study. |

## Native endpoint

Through the native ClinicalTrials.gov API, this operation is `GET /studies/:nctId` (base URL `https://clinicaltrials.gov/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-study.md) for the provider-specific parameters and requirements.

