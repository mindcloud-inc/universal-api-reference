# Trello: Get Card

Retrieves a card from Trello.

```
POST https://connect.mindcloud.co/v2/universal/apps/trello/actions/get-card/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trello `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trello/actions/get-card/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trello/actions/get-card/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "closed": true,
      "dateLastActivity": "string",
      "desc": "string",
      "id": "string",
      "idBoard": "string",
      "idList": "string",
      "idMembers": [
        "string"
      ],
      "labels": [
        "string"
      ],
      "name": "Ava Chen",
      "shortUrl": "https://example.com",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `closed` | boolean |  |
| `dateLastActivity` | string |  |
| `desc` | string |  |
| `id` | string |  |
| `idBoard` | string |  |
| `idList` | string |  |
| `idMembers[]` | string |  |
| `labels[]` | string |  |
| `name` | string |  |
| `shortUrl` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Trello API, this operation is `GET cards/:id` (base URL `https://api.trello.com/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-card.md) for the provider-specific parameters and requirements.

