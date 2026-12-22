# DailyMed: List RxCUIs

Retrieves RxCUIs from DailyMed.

```
POST https://connect.mindcloud.co/v2/universal/apps/dailyMed/actions/list-rxcuis/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DailyMed `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dailyMed/actions/list-rxcuis/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dailyMed/actions/list-rxcuis/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rxcui` | string | no | Unique Identifier code for an RxConcept. |
| `rxstring` | string | no | RxString value of an RxConcept. Default: `acetaminophen`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `rxtty` | string | no | RxNorm term type, such as PSN, SBD, SCD, BPCK, GPCK, or SY. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "rxcui": 1,
      "rxstring": "string",
      "rxtty": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `rxcui` | number | RxNorm Concept Unique Identifier. |
| `rxstring` | string | RxNorm string. |
| `rxtty` | string | RxNorm term type. |

## Native endpoint

Through the native DailyMed API, this operation is `GET /rxcuis.json` (base URL `https://dailymed.nlm.nih.gov/dailymed/services/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-rxcuis.md) for the provider-specific parameters and requirements.

