# ForceManager: Create Opportunity

Creates a new opportunity in ForceManager.

```
POST https://connect.mindcloud.co/v2/universal/apps/forceManager/actions/create-opportunity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ForceManager `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/forceManager/actions/create-opportunity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "topic": "string",
    "probability": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/forceManager/actions/create-opportunity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "topic": "string",
      "probability": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `topic` | string | yes | Topic of the opportunity. |
| `probability` | number | yes | Probability of the opportunity. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": "string",
      "amount": 1,
      "closingDateExpected": "2026-05-07T12:00:00.000Z",
      "comments": "string",
      "id": 1,
      "probability": 1,
      "topic": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string | Address line 1 of the opportunity. |
| `amount` | number | Amount of the opportunity. |
| `closingDateExpected` | date | Expected closing date of the opportunity. |
| `comments` | string | Comments for the opportunity. |
| `id` | number | Unique identifier for the opportunity. |
| `probability` | number | Probability of the opportunity. |
| `topic` | string | Topic of the opportunity. |

## Native endpoint

Through the native ForceManager API, this operation is `POST /opportunities`. The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-opportunity.md) for the provider-specific parameters and requirements.

