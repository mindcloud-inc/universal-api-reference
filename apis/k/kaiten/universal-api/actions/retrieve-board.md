# Kaiten: Retrieve Board

Retrieves a board from Kaiten.

```
POST https://connect.mindcloud.co/v2/universal/apps/kaiten/actions/retrieve-board/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kaiten `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kaiten/actions/retrieve-board/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "spaceId": 1,
    "boardId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kaiten/actions/retrieve-board/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "spaceId": 1,
      "boardId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `spaceId` | number | yes | The Kaiten space ID. |
| `boardId` | number | yes | The Kaiten board ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "board_id": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "default_card_type_id": 1,
      "description": "string",
      "email_key": "ava@example.com",
      "id": 1,
      "primary_path": true,
      "space_id": 1,
      "title": "string",
      "uid": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `board_id` | number |  |
| `created` | date |  |
| `default_card_type_id` | number |  |
| `description` | string |  |
| `email_key` | string |  |
| `id` | number |  |
| `primary_path` | boolean |  |
| `space_id` | number |  |
| `title` | string |  |
| `uid` | string |  |
| `updated` | date |  |

## Native endpoint

Through the native Kaiten API, this operation is `GET /spaces/:spaceId/boards/:boardId` (base URL `https://{{credentials.companyDomain}}.kaiten.ru/api/latest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-board.md) for the provider-specific parameters and requirements.

