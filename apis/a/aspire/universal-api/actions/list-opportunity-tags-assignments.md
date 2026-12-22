# Aspire: List Opportunity Tags Assignments

Retrieves opportunity tags from your Aspire account.

```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-opportunity-tags-assignments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-opportunity-tags-assignments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-opportunity-tags-assignments/run', {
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
| `filter` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "OpportunityID": 1,
      "OpportunityName": "Ava Chen",
      "OpportunityTagID": 1,
      "TagID": 1,
      "TagName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `OpportunityID` | number |  |
| `OpportunityName` | string |  |
| `OpportunityTagID` | number |  |
| `TagID` | number |  |
| `TagName` | string |  |

## Native endpoint

Through the native Aspire API, this operation is `GET OpportunityTags` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-opportunity-tags-assignments.md) for the provider-specific parameters and requirements.

