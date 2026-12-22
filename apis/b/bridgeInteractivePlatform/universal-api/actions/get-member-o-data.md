# Bridge Interactive Platform: Get member (OData)

Retrieves a member from Bridge Interactive Platform.

```
POST https://connect.mindcloud.co/v2/universal/apps/bridgeInteractivePlatform/actions/get-member-o-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bridge Interactive Platform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridgeInteractivePlatform/actions/get-member-o-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataset": "test",
    "MemberKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridgeInteractivePlatform/actions/get-member-o-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataset": "test",
      "MemberKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataset` | string | yes | Bridge dataset code. This tenant was validated against dataset test. Default: `test`. |
| `MemberKey` | string | yes | OData member identifier from Bridge. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "MemberEmail": "ava@example.com",
      "MemberFullName": "Ava Chen",
      "MemberKey": "string",
      "MemberMlsId": "string",
      "MemberStatus": "string",
      "OfficeKey": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `MemberEmail` | string |  |
| `MemberFullName` | string |  |
| `MemberKey` | string |  |
| `MemberMlsId` | string |  |
| `MemberStatus` | string |  |
| `OfficeKey` | string |  |

## Native endpoint

Through the native Bridge Interactive Platform API, this operation is `GET /OData/:dataset/Member(':MemberKey')` (base URL `https://api.bridgedataoutput.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-member-o-data.md) for the provider-specific parameters and requirements.

