# Billit: Update Party

Updates an existing party in Billit.

```
POST https://connect.mindcloud.co/v2/universal/apps/billit/actions/update-party/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billit/actions/update-party/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "partyID": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billit/actions/update-party/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "partyID": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `partyID` | number | yes | Billit PartyID. |
| `Name` | string | no | Updated display name. |
| `VATNumber` | string | no | Updated VAT number. |
| `Addresses[]` | array<object> | no | Updated addresses array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | string | Billit patch response payload. |

## Native endpoint

Through the native Billit API, this operation is `PATCH /v1/parties/:partyID` (base URL `https://api.sandbox.billit.be`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-party.md) for the provider-specific parameters and requirements.

