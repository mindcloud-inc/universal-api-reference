# Namsor: Name US Race Ethnicity Batch

Retrieves likely US race and ethnicity for names in Namsor.

```
POST https://connect.mindcloud.co/v2/universal/apps/namsor/actions/name-us-race-ethnicity-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Namsor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/namsor/actions/name-us-race-ethnicity-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "personalNames": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/namsor/actions/name-us-race-ethnicity-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "personalNames": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `personalNames` | list<object> | yes | Array of personal name objects. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "personalNames": [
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
| `personalNames` | array<object> |  |

## Native endpoint

Through the native Namsor API, this operation is `POST /api2/json/usRaceEthnicityBatch` (base URL `https://v2.namsor.com/NamSorAPIv2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/name-us-race-ethnicity-batch.md) for the provider-specific parameters and requirements.

