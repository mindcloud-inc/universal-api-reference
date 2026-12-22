# Kylas CRM: Check Lead Duplicates



```
POST https://connect.mindcloud.co/v2/universal/apps/kylasCRM/actions/check-lead-duplicates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kylas CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kylasCRM/actions/check-lead-duplicates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kylasCRM/actions/check-lead-duplicates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leadId` | string | no | The Kylas lead ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hasDuplicate": true,
      "message": "string",
      "metaData": {},
      "records": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hasDuplicate` | boolean | Whether the lead has duplicates. |
| `message` | string | Optional message from Kylas about duplicate evaluation. |
| `metaData` | object | Additional metadata for duplicate records. |
| `records` | object | Duplicate lead records payload, when duplicates are present. |

## Native endpoint

Through the native Kylas CRM API, this operation is `GET /leads/{leadId}/has-duplicates` (base URL `https://api.kylas.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-lead-duplicates.md) for the provider-specific parameters and requirements.

