# Vouchsafe: Perform Credit Bureau Smart Lookup

Runs a credit bureau smart lookup in Vouchsafe.

```
POST https://connect.mindcloud.co/v2/universal/apps/vouchsafe/actions/perform-credit-bureau-smart-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vouchsafe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vouchsafe/actions/perform-credit-bureau-smart-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "firstName": "Ava",
    "lastName": "Chen",
    "firstLineOfAddress": "string",
    "postcode": "string",
    "dateOfBirth": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vouchsafe/actions/perform-credit-bureau-smart-lookup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "firstName": "Ava",
      "lastName": "Chen",
      "firstLineOfAddress": "string",
      "postcode": "string",
      "dateOfBirth": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `firstName` | string | yes | Given name(s). |
| `lastName` | string | yes | Family name. |
| `firstLineOfAddress` | string | yes | First line of address taken from the postcode lookup results. |
| `postcode` | string | yes | Postcode used in the postcode lookup. |
| `dateOfBirth` | string | yes | Date of birth in YYYY-MM-DD or ISO 8601 format. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Vouchsafe API returns.

## Native endpoint

Through the native Vouchsafe API, this operation is `POST /smart-lookups` (base URL `https://app.vouchsafe.id/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/perform-credit-bureau-smart-lookup.md) for the provider-specific parameters and requirements.

