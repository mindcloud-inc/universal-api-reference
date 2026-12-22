# Salespanel: List Contact Activities

Retrieves activities for a contact in Salespanel by ID or email.

```
POST https://connect.mindcloud.co/v2/universal/apps/salespanel/actions/list-contact-activities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Salespanel `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salespanel/actions/list-contact-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salespanel/actions/list-contact-activities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | string | yes | The unique ID of the contact whose activities you want to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activityIdentifier": "string",
      "activityType": "string",
      "category": "string",
      "createdOn": "2026-05-07T12:00:00.000Z",
      "form": true,
      "label": "string",
      "link": "https://example.com",
      "metadata": {
        "loggedIn": true,
        "pageUrl": "https://example.com",
        "videoId": "string"
      },
      "pageDuration": 1,
      "pageTitle": "string",
      "referrerLink": "https://example.com",
      "subject": "string",
      "utmParams": {
        "utmSource": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activityIdentifier` | string |  |
| `activityType` | string |  |
| `category` | string |  |
| `createdOn` | date |  |
| `form` | boolean |  |
| `label` | string |  |
| `link` | string |  |
| `metadata.loggedIn` | boolean |  |
| `metadata.pageUrl` | string |  |
| `metadata.videoId` | string |  |
| `pageDuration` | number |  |
| `pageTitle` | string |  |
| `referrerLink` | string |  |
| `subject` | string |  |
| `utmParams.utmSource` | string |  |

## Native endpoint

Through the native Salespanel API, this operation is `GET /contacts/:contact_id/activities/` (base URL `https://salespanel.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-contact-activities.md) for the provider-specific parameters and requirements.

