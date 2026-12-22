# ManyReach: Get Prospect

Retrieves a prospect from ManyReach.

```
POST https://connect.mindcloud.co/v2/universal/apps/manyReach/actions/get-prospect/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ManyReach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/manyReach/actions/get-prospect/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/manyReach/actions/get-prospect/run', {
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
| `id` | string | no | Prospect ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "baseListId": 1,
      "city": "string",
      "company": "string",
      "companySize": "string",
      "companySocial": "string",
      "country": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customImageUrl": "https://example.com",
      "domain": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "icebreaker": "string",
      "industry": "string",
      "jobPosition": "string",
      "lastName": "Chen",
      "location": "string",
      "logoUrl": "https://example.com",
      "notes": "string",
      "personalSocial": "string",
      "phone": "string",
      "prospectId": 1,
      "screenshotUrl": "https://example.com",
      "sendingActive": true,
      "sendingStatus": "string",
      "state": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseListId` | number |  |
| `city` | string |  |
| `company` | string |  |
| `companySize` | string |  |
| `companySocial` | string |  |
| `country` | string |  |
| `createdAt` | date |  |
| `customImageUrl` | string |  |
| `domain` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `icebreaker` | string |  |
| `industry` | string |  |
| `jobPosition` | string |  |
| `lastName` | string |  |
| `location` | string |  |
| `logoUrl` | string |  |
| `notes` | string |  |
| `personalSocial` | string |  |
| `phone` | string |  |
| `prospectId` | number |  |
| `screenshotUrl` | string |  |
| `sendingActive` | boolean |  |
| `sendingStatus` | string |  |
| `state` | string |  |
| `website` | string |  |

## Native endpoint

Through the native ManyReach API, this operation is `GET https://api.manyreach.com/api/v2/prospects/:id` (base URL `https://api.manyreach.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-prospect.md) for the provider-specific parameters and requirements.

