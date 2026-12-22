# Middesk: Retrieve website analysis for a business

Retrieves website analysis for a business in Middesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-business-website/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Middesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-business-website/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "businessId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/middesk/actions/get-business-website/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "businessId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `businessId` | string | yes | ID of the business whose website analysis you want to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addresses": [
        {}
      ],
      "businessId": "string",
      "businessNameMatch": true,
      "category": "string",
      "createdAt": "string",
      "description": "string",
      "domain": {},
      "emailAddresses": [
        {}
      ],
      "error": "string",
      "httpStatusCode": 1,
      "id": "string",
      "names": [
        {}
      ],
      "object": "string",
      "pages": [
        {}
      ],
      "parked": true,
      "people": [
        {}
      ],
      "phoneNumbers": [
        {}
      ],
      "platform": "string",
      "postsSummary": "string",
      "rating": {},
      "reviewsSummary": "string",
      "status": "string",
      "submitted": true,
      "title": "string",
      "updatedAt": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addresses` | array<object> |  |
| `businessId` | string |  |
| `businessNameMatch` | boolean |  |
| `category` | string |  |
| `createdAt` | string |  |
| `description` | string |  |
| `domain` | object |  |
| `emailAddresses` | array<object> |  |
| `error` | string |  |
| `httpStatusCode` | number |  |
| `id` | string |  |
| `names` | array<object> |  |
| `object` | string |  |
| `pages` | array<object> |  |
| `parked` | boolean |  |
| `people` | array<object> |  |
| `phoneNumbers` | array<object> |  |
| `platform` | string |  |
| `postsSummary` | string |  |
| `rating` | object |  |
| `reviewsSummary` | string |  |
| `status` | string |  |
| `submitted` | boolean |  |
| `title` | string |  |
| `updatedAt` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Middesk API, this operation is `GET /businesses/:business_id/website` (base URL `https://api.middesk.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-business-website.md) for the provider-specific parameters and requirements.

