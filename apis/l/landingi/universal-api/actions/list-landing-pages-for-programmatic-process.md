# Landingi: List Landing Pages for Programmatic Process

Retrieves landing pages for a Landingi programmatic process.

```
POST https://connect.mindcloud.co/v2/universal/apps/landingi/actions/list-landing-pages-for-programmatic-process/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Landingi `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/landingi/actions/list-landing-pages-for-programmatic-process/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "processUuid": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/landingi/actions/list-landing-pages-for-programmatic-process/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "processUuid": "string"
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
| `processUuid` | string | yes | Programmatic process UUID. |
| `filters` | object | no |  |
| `filters.query` | string | no | Search by landing page name or assigned URL. |
| `filters.status` | string | no | Filter by landing page status. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "identifier": "string",
      "name": "Ava Chen",
      "published": true,
      "status": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the landing page is archived. |
| `identifier` | string | Landing page identifier. |
| `name` | string | Landing page name. |
| `published` | boolean | Whether the landing page is published. |
| `status` | string | Current landing page status. |
| `url` | string | Landing page URL. |

## Native endpoint

Through the native Landingi API, this operation is `GET /landing-page/programmatic/processes/:processUuid/landing-pages` (base URL `https://api.landingi.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-landing-pages-for-programmatic-process.md) for the provider-specific parameters and requirements.

