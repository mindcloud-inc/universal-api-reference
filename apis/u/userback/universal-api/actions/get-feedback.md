# Userback: Get Feedback

Retrieves a Userback feedback item by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/userback/actions/get-feedback/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Userback `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/userback/actions/get-feedback/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "feedbackId": "7378423"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/userback/actions/get-feedback/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "feedbackId": "7378423"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `feedbackId` | number | yes | Feedback ID to retrieve. Example: `7378423`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowPublicComment": true,
      "created": "string",
      "description": "string",
      "dueDate": "string",
      "email": "ava@example.com",
      "feedbackType": "string",
      "id": 1,
      "isPinned": true,
      "isPortalApproved": true,
      "isShared": true,
      "modified": "string",
      "name": "Ava Chen",
      "pageUrl": "https://example.com",
      "priority": "string",
      "projectId": 1,
      "rating": "string",
      "screenshots": [
        {
          "created": "string",
          "height": 1,
          "id": 1,
          "url": "https://example.com",
          "width": 1
        }
      ],
      "session": {
        "colorDepth": 1,
        "dpi": 1,
        "resolutionX": 1,
        "resolutionY": 1,
        "userAgent": "string",
        "windowHeight": 1,
        "windowWidth": 1
      },
      "shareUrl": "https://example.com",
      "title": "string",
      "userIdentification": "string",
      "voteCount": 1,
      "workflow": {
        "color": "string",
        "id": 1,
        "name": "Ava Chen",
        "sort": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowPublicComment` | boolean |  |
| `created` | string |  |
| `description` | string |  |
| `dueDate` | string |  |
| `email` | string |  |
| `feedbackType` | string |  |
| `id` | number |  |
| `isPinned` | boolean |  |
| `isPortalApproved` | boolean |  |
| `isShared` | boolean |  |
| `modified` | string |  |
| `name` | string |  |
| `pageUrl` | string |  |
| `priority` | string |  |
| `projectId` | number |  |
| `rating` | string |  |
| `screenshots[].created` | string |  |
| `screenshots[].height` | number |  |
| `screenshots[].id` | number |  |
| `screenshots[].url` | string |  |
| `screenshots[].width` | number |  |
| `session.colorDepth` | number |  |
| `session.dpi` | number |  |
| `session.resolutionX` | number |  |
| `session.resolutionY` | number |  |
| `session.userAgent` | string |  |
| `session.windowHeight` | number |  |
| `session.windowWidth` | number |  |
| `shareUrl` | string |  |
| `title` | string |  |
| `userIdentification` | string |  |
| `voteCount` | number |  |
| `workflow.color` | string |  |
| `workflow.id` | number |  |
| `workflow.name` | string |  |
| `workflow.sort` | number |  |

## Native endpoint

Through the native Userback API, this operation is `GET /feedback/:id` (base URL `https://rest.userback.io/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-feedback.md) for the provider-specific parameters and requirements.

