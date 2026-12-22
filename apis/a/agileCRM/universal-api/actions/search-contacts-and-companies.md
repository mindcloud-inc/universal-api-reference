# Agile CRM: Search Contacts and Companies

Finds contacts and companies in Agile CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/agileCRM/actions/search-contacts-and-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agile CRM `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agileCRM/actions/search-contacts-and-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "john@example.com"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agileCRM/actions/search-contacts-and-companies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "john@example.com"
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
| `q` | string | yes | Search term (email, name, or keyword). Example: `john@example.com`. |
| `type` | string | no | Entity type filter (PERSON or COMPANY). Example: `PERSON`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "concurrentSaveAllowed": true,
      "count": 1,
      "createdTime": "2026-05-07T12:00:00.000Z",
      "cursor": "string",
      "entityType": "string",
      "formId": 1,
      "id": 1,
      "isClientImport": true,
      "isDuplicateExisted": true,
      "isDuplicateVerificationFailed": true,
      "isLeadConverted": true,
      "kloutScore": "string",
      "lastCalled": "2026-05-07T12:00:00.000Z",
      "lastCampaignEmaild": "2026-05-07T12:00:00.000Z",
      "lastContacted": "2026-05-07T12:00:00.000Z",
      "lastEmailed": "2026-05-07T12:00:00.000Z",
      "leadConvertedTime": "2026-05-07T12:00:00.000Z",
      "leadScore": 1,
      "leadSourceId": 1,
      "leadStatusId": 1,
      "owner": {
        "calendarUrl": "https://example.com",
        "calendarURL": "https://example.com",
        "domain": "string",
        "email": "ava@example.com",
        "id": 1,
        "name": "Ava Chen",
        "phone": "string",
        "pic": "string",
        "scheduleId": "string"
      },
      "properties": [
        {
          "name": "Ava Chen",
          "type": "string",
          "value": "string"
        }
      ],
      "restoredTime": "2026-05-07T12:00:00.000Z",
      "source": "string",
      "starValue": 1,
      "tags": [
        "string"
      ],
      "tagsWithTime": [
        {
          "availableCount": 1,
          "createdTime": "2026-05-07T12:00:00.000Z",
          "entityType": "string",
          "tag": "string"
        }
      ],
      "trashedTime": "2026-05-07T12:00:00.000Z",
      "type": "string",
      "updatedTime": "2026-05-07T12:00:00.000Z",
      "viewed": {
        "viewedTime": "2026-05-07T12:00:00.000Z"
      },
      "viewedTime": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `concurrentSaveAllowed` | boolean |  |
| `count` | number |  |
| `createdTime` | date |  |
| `cursor` | string |  |
| `entityType` | string |  |
| `formId` | number |  |
| `id` | number |  |
| `isClientImport` | boolean |  |
| `isDuplicateExisted` | boolean |  |
| `isDuplicateVerificationFailed` | boolean |  |
| `isLeadConverted` | boolean |  |
| `kloutScore` | string |  |
| `lastCalled` | date |  |
| `lastCampaignEmaild` | date |  |
| `lastContacted` | date |  |
| `lastEmailed` | date |  |
| `leadConvertedTime` | date |  |
| `leadScore` | number |  |
| `leadSourceId` | number |  |
| `leadStatusId` | number |  |
| `owner.calendarUrl` | string |  |
| `owner.calendarURL` | string |  |
| `owner.domain` | string |  |
| `owner.email` | string |  |
| `owner.id` | number |  |
| `owner.name` | string |  |
| `owner.phone` | string |  |
| `owner.pic` | string |  |
| `owner.scheduleId` | string |  |
| `properties[].name` | string |  |
| `properties[].type` | string |  |
| `properties[].value` | string |  |
| `restoredTime` | date |  |
| `source` | string |  |
| `starValue` | number |  |
| `tags[]` | string |  |
| `tagsWithTime[].availableCount` | number |  |
| `tagsWithTime[].createdTime` | date |  |
| `tagsWithTime[].entityType` | string |  |
| `tagsWithTime[].tag` | string |  |
| `trashedTime` | date |  |
| `type` | string |  |
| `updatedTime` | date |  |
| `viewed.viewedTime` | date |  |
| `viewedTime` | date |  |

## Native endpoint

Through the native Agile CRM API, this operation is `GET /search` (base URL `https://mindcloud.agilecrm.com/dev/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-contacts-and-companies.md) for the provider-specific parameters and requirements.

