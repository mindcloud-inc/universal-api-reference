# Follow Up Boss: Check Duplicate Person

Finds duplicate people in Follow Up Boss by email or phone.

```
POST https://connect.mindcloud.co/v2/universal/apps/followUpBossV2/actions/check-duplicate-person/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Follow Up Boss `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/followUpBossV2/actions/check-duplicate-person/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/followUpBossV2/actions/check-duplicate-person/run', {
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
| `email` | string | no | Email address to check for an existing person. |
| `phone` | string | no | Phone number to check for an existing person. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignedTo": "string",
      "found": true,
      "matchedBy": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignedTo` | string |  |
| `found` | boolean |  |
| `matchedBy` | string |  |

## Native endpoint

Through the native Follow Up Boss API, this operation is `GET people/checkDuplicate` (base URL `https://api.followupboss.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-duplicate-person.md) for the provider-specific parameters and requirements.

