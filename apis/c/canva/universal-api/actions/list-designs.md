# Canva: List Designs

Retrieves designs from the current Canva user's projects.

```
POST https://connect.mindcloud.co/v2/universal/apps/canva/actions/list-designs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Canva `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/canva/actions/list-designs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/canva/actions/list-designs/run', {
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
| `query` | string | no | Search term used to filter the user's designs. |
| `ownership` | list | no | Filter designs by whether they are owned by or shared with the user. One of: `any`, `owned`, `shared`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `continuation` | string | no | Continuation token returned by a previous List Designs call. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "createdAt": 1,
          "id": "string",
          "owner": {
            "teamId": "string",
            "userId": "string"
          },
          "pageCount": 1,
          "title": "string",
          "updatedAt": 1,
          "urls": {
            "editUrl": "https://example.com",
            "viewUrl": "https://example.com"
          }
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
| `items` | array<object> |  |
| `items[].createdAt` | number |  |
| `items[].id` | string |  |
| `items[].owner` | object |  |
| `items[].owner.teamId` | string |  |
| `items[].owner.userId` | string |  |
| `items[].pageCount` | number |  |
| `items[].title` | string |  |
| `items[].updatedAt` | number |  |
| `items[].urls` | object |  |
| `items[].urls.editUrl` | string |  |
| `items[].urls.viewUrl` | string |  |

## Native endpoint

Through the native Canva API, this operation is `GET /v1/designs` (base URL `https://api.canva.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-designs.md) for the provider-specific parameters and requirements.

