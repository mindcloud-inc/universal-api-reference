# Clearout: Find MX Records

Retrieves MX records for a domain from Clearout.

```
POST https://connect.mindcloud.co/v2/universal/apps/clearout/actions/find-mx-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clearout `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clearout/actions/find-mx-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clearout/actions/find-mx-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Find MX records for domain |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `timeout` | number | no | Request wait time (in milliseconds), Maximum allowed wait time should not exceed 110000 milliseconds Default: `90000`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": "string",
      "mxRecords": {
        "exchange": "string",
        "priority": 1
      },
      "timeTaken": 1,
      "verifiedOn": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string |  |
| `mxRecords` | array<object> |  |
| `mxRecords.exchange` | string |  |
| `mxRecords.priority` | number |  |
| `timeTaken` | number |  |
| `verifiedOn` | date |  |

## Native endpoint

Through the native Clearout API, this operation is `POST /domain/resolve/mx` (base URL `https://api.clearout.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-mx-records.md) for the provider-specific parameters and requirements.

