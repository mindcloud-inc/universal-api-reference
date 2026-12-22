# Kaiten: Retrieve Space

Retrieves a space from Kaiten.

```
POST https://connect.mindcloud.co/v2/universal/apps/kaiten/actions/retrieve-space/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kaiten `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kaiten/actions/retrieve-space/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "spaceId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kaiten/actions/retrieve-space/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "spaceId": 1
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "access": "string",
      "archived": true,
      "boards": [
        {
          "id": 1,
          "title": "string"
        }
      ],
      "company_id": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "path": "string",
      "primary_path": true,
      "sort_order": 1,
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
| `access` | string |  |
| `archived` | boolean |  |
| `boards[].id` | number |  |
| `boards[].title` | string |  |
| `company_id` | number |  |
| `created` | date |  |
| `id` | number |  |
| `path` | string |  |
| `primary_path` | boolean |  |
| `sort_order` | number |  |
| `title` | string |  |
| `uid` | string |  |
| `updated` | date |  |

## Native endpoint

Through the native Kaiten API, this operation is `GET /spaces/:spaceId` (base URL `https://{{credentials.companyDomain}}.kaiten.ru/api/latest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-space.md) for the provider-specific parameters and requirements.

