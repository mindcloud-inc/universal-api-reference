# Streak: Search Boxes, Contacts, and Organizations

Finds boxes, contacts, and organizations in Streak by query.

```
POST https://connect.mindcloud.co/v2/universal/apps/streak/actions/search-boxes-contacts-and-organizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Streak `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/streak/actions/search-boxes-contacts-and-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/streak/actions/search-boxes-contacts-and-organizations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Search term used to find boxes, contacts, and organizations. |
| `pipelineKey` | string<string> | no | Limit box results to one or more pipelines. Accepts multiple values as an array. |
| `stageKey` | string<string> | no | Limit box results to one or more stages. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "page": 1,
      "query": "string",
      "results": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `page` | number | The current search results page. |
| `query` | string | The search term that was executed. |
| `results` | object | The search results grouped by boxes, contacts, and organizations. |

## Native endpoint

Through the native Streak API, this operation is `GET /api/v1/search` (base URL `https://api.streak.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-boxes-contacts-and-organizations.md) for the provider-specific parameters and requirements.

