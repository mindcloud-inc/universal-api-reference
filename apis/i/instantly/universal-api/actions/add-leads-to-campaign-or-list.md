# Instantly: Add Leads To Campaign Or List

Adds leads to a campaign or list in Instantly.

```
POST https://connect.mindcloud.co/v2/universal/apps/instantly/actions/add-leads-to-campaign-or-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instantly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instantly/actions/add-leads-to-campaign-or-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leads[]": [
      {}
    ],
    "listId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instantly/actions/add-leads-to-campaign-or-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leads[]": [{}],
      "listId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leads[]` | array<object> | yes | Array of lead objects to add. |
| `listId` | string | yes | List ID to add leads to. Use this or campaign ID, not both. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_leads": [
        {}
      ],
      "duplicate_email_count": 1,
      "duplicated_leads": 1,
      "in_blocklist": 1,
      "incomplete_count": 1,
      "invalid_email_count": 1,
      "leads_uploaded": 1,
      "skipped_count": 1,
      "status": "string",
      "total_sent": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_leads` | array<object> |  |
| `duplicate_email_count` | number |  |
| `duplicated_leads` | number |  |
| `in_blocklist` | number |  |
| `incomplete_count` | number |  |
| `invalid_email_count` | number |  |
| `leads_uploaded` | number |  |
| `skipped_count` | number |  |
| `status` | string |  |
| `total_sent` | number |  |

## Native endpoint

Through the native Instantly API, this operation is `POST /api/v2/leads/add` (base URL `https://api.instantly.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-leads-to-campaign-or-list.md) for the provider-specific parameters and requirements.

