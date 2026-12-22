# LeadTable: Upsert lead field



```
POST https://connect.mindcloud.co/v2/universal/apps/leadTable/actions/upsert-lead-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LeadTable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadTable/actions/upsert-lead-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leadID": "string",
    "question": "string",
    "answer": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadTable/actions/upsert-lead-field/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leadID": "string",
      "question": "string",
      "answer": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leadID` | string | yes | The lead to update. |
| `question` | string | yes | The lead field name to create or update. |
| `answer` | string | yes | The value to store in the selected lead field. |
| `setVisibleInProfile` | boolean | no | Whether the field should be visible in the lead profile. |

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
| `lead` | object | Updated lead record. |

## Native endpoint

Through the native LeadTable API, this operation is `PUT /lead/{leadID}` (base URL `https://api.lead-table.com/api/v3/external`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upsert-lead-field.md) for the provider-specific parameters and requirements.

