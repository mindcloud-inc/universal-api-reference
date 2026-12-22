# Swipe One: List Contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/swipeOne/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Swipe One `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swipeOne/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/swipeOne/actions/list-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | string | yes |  |
| `searchText` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "contacts": [
          {
            "contactSource": "string",
            "country": "string",
            "createdAt": "string",
            "createdBy": {
              "id": "string",
              "name": "Ava Chen",
              "type": "string"
            },
            "customerLifetimeValue": {},
            "email": "ava@example.com",
            "emailVerificationStatus": "ava@example.com",
            "eventsSummary": {
              "taskCreated": {
                "count": 1,
                "latestTimestamp": "string"
              }
            },
            "fullName": "Ava Chen",
            "Id": "string",
            "jobTitle": "string",
            "lastActivityDate": "string",
            "marketingEmailSubscriptionStatus": "ava@example.com",
            "meta": {
              "count": {
                "lowerBound": 1
              }
            },
            "npsScore": 1,
            "ordersCount": 1,
            "paginationToken": "string",
            "phone": {
              "countryCode": "string",
              "number": "string"
            },
            "status": "string",
            "tags": [
              "string"
            ],
            "updatedAt": "string",
            "V": 1,
            "website": "string",
            "whatsappMarketingConsent": "string",
            "whatsappMessageUndeliverable": true,
            "workspaceId": "string"
          }
        ],
        "count": 1,
        "searchAfter": "string",
        "searchBefore": "string"
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.contacts[].contactSource` | string |  |
| `data.contacts[].country` | string |  |
| `data.contacts[].createdAt` | string |  |
| `data.contacts[].createdBy.id` | string |  |
| `data.contacts[].createdBy.name` | string |  |
| `data.contacts[].createdBy.type` | string |  |
| `data.contacts[].customerLifetimeValue` | object |  |
| `data.contacts[].email` | string |  |
| `data.contacts[].emailVerificationStatus` | string |  |
| `data.contacts[].eventsSummary.taskCreated.count` | number |  |
| `data.contacts[].eventsSummary.taskCreated.latestTimestamp` | string |  |
| `data.contacts[].fullName` | string |  |
| `data.contacts[].Id` | string |  |
| `data.contacts[].jobTitle` | string |  |
| `data.contacts[].lastActivityDate` | string |  |
| `data.contacts[].marketingEmailSubscriptionStatus` | string |  |
| `data.contacts[].meta.count.lowerBound` | number |  |
| `data.contacts[].npsScore` | number |  |
| `data.contacts[].ordersCount` | number |  |
| `data.contacts[].paginationToken` | string |  |
| `data.contacts[].phone.countryCode` | string |  |
| `data.contacts[].phone.number` | string |  |
| `data.contacts[].status` | string |  |
| `data.contacts[].tags[]` | string |  |
| `data.contacts[].updatedAt` | string |  |
| `data.contacts[].V` | number |  |
| `data.contacts[].website` | string |  |
| `data.contacts[].whatsappMarketingConsent` | string |  |
| `data.contacts[].whatsappMessageUndeliverable` | boolean |  |
| `data.contacts[].workspaceId` | string |  |
| `data.count` | number |  |
| `data.searchAfter` | string |  |
| `data.searchBefore` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Swipe One API, this operation is `GET /workspaces/:workspaceId/contacts` (base URL `https://api.swipeone.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

