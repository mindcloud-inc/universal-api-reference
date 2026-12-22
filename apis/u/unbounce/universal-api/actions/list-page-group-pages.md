# Unbounce: List Page Group Pages

Retrieves pages for an Unbounce page group.

```
POST https://connect.mindcloud.co/v2/universal/apps/unbounce/actions/list-page-group-pages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Unbounce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unbounce/actions/list-page-group-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "page_group_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unbounce/actions/list-page-group-pages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "page_group_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page_group_id` | string | yes | Unbounce page group ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "metadata": {},
      "pages": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `metadata` | object | Collection metadata from the Unbounce example response, including count, documentation, location, and related links. |
| `pages` | array<object> | Array of page objects from the Unbounce example response for the page group. |

## Native endpoint

Through the native Unbounce API, this operation is `GET /page_groups/:page_group_id/pages` (base URL `https://api.unbounce.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-page-group-pages.md) for the provider-specific parameters and requirements.

