# Testlify: List Candidate Assessments

Retrieves assessments associated with a specific Testlify candidate.

```
POST https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-candidate-assessments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Testlify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-candidate-assessments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "candidateId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testlify/actions/list-candidate-assessments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "candidateId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `candidateId` | string | yes | Candidate identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assessmentId": "string",
      "attemptIndex": 1,
      "candidateId": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assessmentId` | string |  |
| `attemptIndex` | number |  |
| `candidateId` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Testlify API, this operation is `GET /v1/assessment/:candidateId/assessments` (base URL `https://api.testlify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-candidate-assessments.md) for the provider-specific parameters and requirements.

