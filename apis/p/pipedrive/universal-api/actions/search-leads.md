# Pipedrive: Search Leads

Finds leads in Pipedrive by search term.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/search-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipedrive `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/search-leads/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/search-leads/run', {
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
| `term` | string | yes | Search term for lead name/title/email. |
| `exactMatch` | boolean | no | Set true to only return exact matches. |
| `limit` | number | no | Max number of results to return. |
| `cursor` | string | no | Pagination cursor from previous response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "item": {
            "currency": {},
            "id": "string",
            "isArchived": true,
            "organization": {
              "id": 1,
              "name": "Ava Chen"
            },
            "owner": {
              "id": 1
            },
            "person": {},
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
| `items[].item.currency` | object |  |
| `items[].item.id` | string |  |
| `items[].item.isArchived` | boolean |  |
| `items[].item.organization.id` | number |  |
| `items[].item.organization.name` | string |  |
| `items[].item.owner.id` | number |  |
| `items[].item.person` | object |  |
| `items[].item.title` | string |  |
| `items[].item.type` | string |  |
| `items[].item.value` | object |  |
| `items[].item.visibleTo` | number |  |
| `items[].resultScore` | number |  |

## Native endpoint

Through the native Pipedrive API, this operation is `GET v2/leads/search` (base URL `{{credentials.accessTokenRequest.api_domain}}/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-leads.md) for the provider-specific parameters and requirements.

