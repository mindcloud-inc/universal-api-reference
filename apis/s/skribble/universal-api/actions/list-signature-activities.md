# Skribble: List Signature Activities

Retrieves signature activities for a business from Skribble.

```
POST https://connect.mindcloud.co/v2/universal/apps/skribble/actions/list-signature-activities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Skribble `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/skribble/actions/list-signature-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endDate": "2026-05-07T12:00:00.000Z",
    "startDate": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/skribble/actions/list-signature-activities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endDate": "2026-05-07T12:00:00.000Z",
      "startDate": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endDate` | date | yes | End of the activity date range in yyyy-MM-dd format. |
| `page` | number | no | Page number starting at 1. |
| `size` | number | no | Number of activities to return per page. |
| `sort` | string | no | Sort order, such as asc or desc. |
| `startDate` | date | yes | Start of the activity date range in yyyy-MM-dd format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activities": [
        {}
      ],
      "current_page": 1,
      "size": 1,
      "total_items": 1,
      "total_pages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activities` | array<object> | Signature activity entries. |
| `current_page` | number | Current page number. |
| `size` | number | Page size returned by Skribble. |
| `total_items` | number | Total signature activities available. |
| `total_pages` | number | Total pages available. |

## Native endpoint

Through the native Skribble API, this operation is `GET /v2/activities/signatures` (base URL `https://api.skribble.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-signature-activities.md) for the provider-specific parameters and requirements.

