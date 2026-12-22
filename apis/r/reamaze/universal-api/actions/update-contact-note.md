# Reamaze: Update Contact Note



```
POST https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/update-contact-note/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reamaze `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/update-contact-note/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactIdentifier": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reamaze/actions/update-contact-note/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactIdentifier": "string",
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactIdentifier` | string | yes | Path parameter for email\|phone. |
| `id` | string | yes | Path parameter for id. |
| `body` | string | no | Body payload field documented on https://www.reamaze.com/api/put_note. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "creator": {},
      "id": 1,
      "note": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `creator` | object |  |
| `id` | number |  |
| `note` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Reamaze API, this operation is `PUT /contacts/:contactIdentifier/notes/:id` (base URL `https://{{credentials.brand}}.reamaze.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-contact-note.md) for the provider-specific parameters and requirements.

