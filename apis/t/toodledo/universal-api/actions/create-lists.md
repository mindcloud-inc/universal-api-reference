# Toodledo: Create Lists

Creates lists in Toodledo.

```
POST https://connect.mindcloud.co/v2/universal/apps/toodledo/actions/create-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Toodledo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/toodledo/actions/create-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lists": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/toodledo/actions/create-lists/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lists": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lists` | string | yes | JSON-encoded array of up to 50 list objects. Each list must include title and ref. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "added": 1,
      "cols": [
        {}
      ],
      "id": "string",
      "keywords": "string",
      "modified": 1,
      "note": "string",
      "ref": "string",
      "rows": 1,
      "title": "string",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `added` | number | Creation timestamp. |
| `cols` | array<object> | Column definitions. |
| `id` | string | List ID. |
| `keywords` | string | List keywords. |
| `modified` | number | Last modification timestamp. |
| `note` | string | List note. |
| `ref` | string | Client correlation reference. |
| `rows` | number | Number of rows. |
| `title` | string | List title. |
| `version` | number | List version number. |

## Native endpoint

Through the native Toodledo API, this operation is `POST /lists/add.php` (base URL `https://api.toodledo.com/3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-lists.md) for the provider-specific parameters and requirements.

