# Paperform: Get Form

Retrieves a form from Paperform.

```
POST https://connect.mindcloud.co/v2/universal/apps/paperform/actions/get-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paperform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paperform/actions/get-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slugOrId": "contact-form"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paperform/actions/get-form/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slugOrId": "contact-form"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slugOrId` | list<string> | yes | Paperform form slug or numeric ID. Example: `contact-form`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountTimezone": "string",
      "additionalUrls": {
        "duplicateUrl": "https://example.com",
        "editUrl": "https://example.com",
        "submissionsUrl": "https://example.com"
      },
      "coverImageUrl": "https://example.com",
      "createdAt": "string",
      "createdAtUtc": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": "string",
      "live": true,
      "slug": "string",
      "spaceId": 1,
      "submissionCount": 1,
      "title": "string",
      "updatedAt": "string",
      "updatedAtUtc": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountTimezone` | string |  |
| `additionalUrls` | object |  |
| `additionalUrls.duplicateUrl` | string |  |
| `additionalUrls.editUrl` | string |  |
| `additionalUrls.submissionsUrl` | string |  |
| `coverImageUrl` | string |  |
| `createdAt` | string |  |
| `createdAtUtc` | date |  |
| `description` | string |  |
| `id` | string |  |
| `live` | boolean |  |
| `slug` | string |  |
| `spaceId` | number |  |
| `submissionCount` | number |  |
| `title` | string |  |
| `updatedAt` | string |  |
| `updatedAtUtc` | date |  |
| `url` | string |  |

## Native endpoint

Through the native Paperform API, this operation is `GET /forms/:slug_or_id` (base URL `https://api.paperform.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form.md) for the provider-specific parameters and requirements.

