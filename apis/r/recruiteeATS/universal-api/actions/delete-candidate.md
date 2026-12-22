# Recruitee ATS: Delete Candidate



```
POST https://connect.mindcloud.co/v2/universal/apps/recruiteeATS/actions/delete-candidate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recruitee ATS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recruiteeATS/actions/delete-candidate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recruiteeATS/actions/delete-candidate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Candidate ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "candidate": {
        "adminappUrl": "https://example.com",
        "adminId": 1,
        "createdAt": "string",
        "deletedAt": "string",
        "deletedByKind": "string",
        "emails": [
          "ava@example.com"
        ],
        "example": true,
        "hasAvatar": true,
        "id": 1,
        "initials": "string",
        "isAnonymous": true,
        "isHired": true,
        "isRevealed": true,
        "lastMessageAt": {},
        "name": "Ava Chen",
        "phones": [
          "string"
        ],
        "photoThumbUrl": "https://example.com",
        "positiveRatings": {},
        "ratingsCount": 1,
        "referrer": {},
        "salutation": {},
        "source": "string",
        "tasksCount": 1,
        "title": {},
        "updatedAt": "string",
        "viewed": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `candidate.adminappUrl` | string |  |
| `candidate.adminId` | number |  |
| `candidate.createdAt` | string |  |
| `candidate.deletedAt` | string |  |
| `candidate.deletedByKind` | string |  |
| `candidate.emails[]` | string |  |
| `candidate.example` | boolean |  |
| `candidate.hasAvatar` | boolean |  |
| `candidate.id` | number |  |
| `candidate.initials` | string |  |
| `candidate.isAnonymous` | boolean |  |
| `candidate.isHired` | boolean |  |
| `candidate.isRevealed` | boolean |  |
| `candidate.lastMessageAt` | object |  |
| `candidate.name` | string |  |
| `candidate.phones[]` | string |  |
| `candidate.photoThumbUrl` | string |  |
| `candidate.positiveRatings` | object |  |
| `candidate.ratingsCount` | number |  |
| `candidate.referrer` | object |  |
| `candidate.salutation` | object |  |
| `candidate.source` | string |  |
| `candidate.tasksCount` | number |  |
| `candidate.title` | object |  |
| `candidate.updatedAt` | string |  |
| `candidate.viewed` | boolean |  |

## Native endpoint

Through the native Recruitee ATS API, this operation is `DELETE /c/:company_id/candidates/:id` (base URL `https://api.recruitee.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-candidate.md) for the provider-specific parameters and requirements.

