# Pipedrive: Search Organizations

Finds organizations in Pipedrive by search term.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/search-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipedrive `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/search-organization/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedrive/actions/search-organization/run', {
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
| `exactMatch` | string | no | Set true to only return exact matches. |
| `fields` | string | no | Comma-separated fields to search in. |
| `term` | string | yes | Search term for organization name. |
| `limit` | number | no | Max number of records to return. |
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
            "address": {},
            "id": 1,
            "name": "Ava Chen",
            "owner": {
              "id": 1
            },
            "type": "string",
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
| `items[].item.address` | object |  |
| `items[].item.id` | number |  |
| `items[].item.name` | string |  |
| `items[].item.owner.id` | number |  |
| `items[].item.type` | string |  |
| `items[].item.visibleTo` | number |  |
| `items[].resultScore` | number |  |

## Native endpoint

Through the native Pipedrive API, this operation is `GET v2/organizations/search` (base URL `{{credentials.accessTokenRequest.api_domain}}/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-organization.md) for the provider-specific parameters and requirements.

