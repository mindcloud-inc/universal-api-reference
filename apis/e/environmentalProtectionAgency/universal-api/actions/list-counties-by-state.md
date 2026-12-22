# Environmental Protection Agency: List Counties By State

Retrieves counties for a state from EPA AQS.

```
POST https://connect.mindcloud.co/v2/universal/apps/environmentalProtectionAgency/actions/list-counties-by-state/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Environmental Protection Agency `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/environmentalProtectionAgency/actions/list-counties-by-state/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "state": "37"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/environmentalProtectionAgency/actions/list-counties-by-state/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "state": "37"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `state` | string | yes | Two-digit state FIPS code, including a leading zero when applicable. Example: `37`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "value_represented": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | EPA AQS code value. |
| `value_represented` | string | Meaning represented by the EPA AQS code. |

## Native endpoint

Through the native Environmental Protection Agency API, this operation is `GET /list/countiesByState` (base URL `https://aqs.epa.gov/data/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-counties-by-state.md) for the provider-specific parameters and requirements.

