# LeadTable: Update lead description



```
POST https://connect.mindcloud.co/v2/universal/apps/leadTable/actions/update-lead-description/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LeadTable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadTable/actions/update-lead-description/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leadID": "string",
    "description": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadTable/actions/update-lead-description/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leadID": "string",
      "description": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leadID` | string | yes | The lead whose description will be replaced. |
| `description` | string | yes | The new lead description. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "lead": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `lead` | object | Lead record after updating the description. |

## Native endpoint

Through the native LeadTable API, this operation is `PUT /lead/{leadID}/description` (base URL `https://api.lead-table.com/api/v3/external`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-lead-description.md) for the provider-specific parameters and requirements.

