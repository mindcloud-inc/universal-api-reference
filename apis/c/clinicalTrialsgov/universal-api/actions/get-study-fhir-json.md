# ClinicalTrials.gov: Get Study FHIR JSON



```
POST https://connect.mindcloud.co/v2/universal/apps/clinicalTrialsgov/actions/get-study-fhir-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClinicalTrials.gov `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clinicalTrialsgov/actions/get-study-fhir-json/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clinicalTrialsgov/actions/get-study-fhir-json/run', {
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
| `nctId` | string | yes | ClinicalTrials.gov study identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entry": [
        {}
      ],
      "resourceType": "string",
      "timestamp": "string",
      "total": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entry` | array<object> | FHIR bundle entries returned for the study. |
| `resourceType` | string | FHIR resource bundle type. |
| `timestamp` | string | Bundle generation timestamp. |
| `total` | number | Number of entries in the bundle. |
| `type` | string | FHIR bundle subtype. |

## Native endpoint

Through the native ClinicalTrials.gov API, this operation is `GET /studies/:nctId` (base URL `https://clinicaltrials.gov/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-study-fhir-json.md) for the provider-specific parameters and requirements.

