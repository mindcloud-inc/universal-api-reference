# Pipedrive: Search Deals

Finds deals in Pipedrive by search term.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/search-deals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipedrive `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/search-deals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "term": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/search-deals/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "term": "string"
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
| `cursor` | string | no | Pagination cursor. |
| `fields` | string | no | Fields to search in. |
| `includeFields` | string | no | Comma-separated additional fields to include. |
| `status` | string | no | Filter by deal status. |
| `term` | string | yes | Search term for deals. |
| `exactMatch` | boolean | no | Match term exactly. |
| `personId` | number | no | Filter by person ID. |
| `organizationId` | number | no | Filter by organization ID. |
| `limit` | number | no | Max results per page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "item": {
            "currency": "string",
            "id": 1,
            "isArchived": true,
            "organization": {
              "address": {},
              "id": 1,
              "name": "Ava Chen"
            },
            "owner": {
              "id": 1
            },
            "person": {},
            "pipeline": {
              "id": 1
            },
            "stage": {
              "id": 1,
              "name": "Ava Chen"
            },
            "status": "string",
            "title": "string",
            "type": "string",
            "value": {},
            "visibleTo": 1
          },
          "resultScore": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items[].item.currency` | string |  |
| `items[].item.id` | number |  |
| `items[].item.isArchived` | boolean |  |
| `items[].item.organization.address` | object |  |
| `items[].item.organization.id` | number |  |
| `items[].item.organization.name` | string |  |
| `items[].item.owner.id` | number |  |
| `items[].item.person` | object |  |
| `items[].item.pipeline.id` | number |  |
| `items[].item.stage.id` | number |  |
| `items[].item.stage.name` | string |  |
| `items[].item.status` | string |  |
| `items[].item.title` | string |  |
| `items[].item.type` | string |  |
| `items[].item.value` | object |  |
| `items[].item.visibleTo` | number |  |
| `items[].resultScore` | number |  |

## Native endpoint

Through the native Pipedrive API, this operation is `GET v2/deals/search` (base URL `{{credentials.accessTokenRequest.api_domain}}/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-deals.md) for the provider-specific parameters and requirements.

