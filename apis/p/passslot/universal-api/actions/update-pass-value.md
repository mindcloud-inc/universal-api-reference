# Passslot: Update Pass Value



```
POST https://connect.mindcloud.co/v2/universal/apps/passslot/actions/update-pass-value/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Passslot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/passslot/actions/update-pass-value/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "passTypeIdentifier": "string",
    "serialNumber": "string",
    "placeholderName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/passslot/actions/update-pass-value/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "passTypeIdentifier": "string",
      "serialNumber": "string",
      "placeholderName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `passTypeIdentifier` | string | yes | Passslot pass type identifier. |
| `serialNumber` | string | yes | Pass serial number. |
| `placeholderName` | string | yes | Template placeholder name to update on the pass. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "placeholderName": "Ava Chen",
      "serialNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `placeholderName` | string | Updated placeholder name. |
| `serialNumber` | string | Pass serial number. |

## Native endpoint

Through the native Passslot API, this operation is `PUT passes/:passTypeIdentifier/:serialNumber/value/:placeholderName` (base URL `https://api.passslot.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-pass-value.md) for the provider-specific parameters and requirements.

