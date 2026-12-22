# Rebrandly: Get Link Details

Retrieves details for a link in Rebrandly.

```
POST https://connect.mindcloud.co/v2/universal/apps/rebrandly/actions/get-link-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rebrandly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rebrandly/actions/get-link-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "3f45c115e8e349f0b6a8e193693b7cda"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rebrandly/actions/get-link-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "3f45c115e8e349f0b6a8e193693b7cda"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique identifier of the branded short link. Example: `3f45c115e8e349f0b6a8e193693b7cda`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clicks": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "creator": {},
      "destination": "string",
      "domain": {},
      "domainId": "string",
      "domainName": "Ava Chen",
      "expiredAt": "2026-05-07T12:00:00.000Z",
      "favourite": true,
      "https": true,
      "id": "string",
      "integrated": true,
      "isPublic": true,
      "linkType": "https://example.com",
      "shortUrl": "https://example.com",
      "slashtag": "string",
      "status": "string",
      "tags": [
        {}
      ],
      "title": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clicks` | number | Click count. |
| `createdAt` | date | Created timestamp. |
| `creator` | object | Creator details. |
| `destination` | string | Destination URL. |
| `domain` | object | Domain details. |
| `domainId` | string | Domain ID. |
| `domainName` | string | Domain name. |
| `expiredAt` | date | Expiration timestamp, if any. |
| `favourite` | boolean | Favourite flag. |
| `https` | boolean | Whether HTTPS is enabled. |
| `id` | string | Link ID. |
| `integrated` | boolean | Whether the link is integrated. |
| `isPublic` | boolean | Whether the link is public. |
| `linkType` | string | Link type. |
| `shortUrl` | string | Short URL. |
| `slashtag` | string | Keyword portion of the short URL. |
| `status` | string | Link status. |
| `tags` | array<object> | Attached tags. |
| `title` | string | Link title. |
| `updatedAt` | date | Last updated timestamp. |

## Native endpoint

Through the native Rebrandly API, this operation is `GET /links/:id` (base URL `https://api.rebrandly.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-link-details.md) for the provider-specific parameters and requirements.

