# ACLU: List Nodes By Type

Retrieves Torture Database nodes by content type.

```
POST https://connect.mindcloud.co/v2/universal/apps/aCLU/actions/list-nodes-by-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ACLU `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aCLU/actions/list-nodes-by-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "document"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aCLU/actions/list-nodes-by-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "document"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Zero-based page number. The docs say page=0 by default. Default: `0`. |
| `name` | string | yes | Use one documented value exactly: agency, Authors/Recipients, Document Types, Techniques, detainee, document, incident, location, official, or source. Default: `document`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "nid": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nid` | number |  |
| `title` | string |  |

## Native endpoint

Through the native ACLU API, this operation is `GET /getnode/retrieve.json` (base URL `https://www.thetorturedatabase.org/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-nodes-by-type.md) for the provider-specific parameters and requirements.

