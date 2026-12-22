# Amiibo API: Get Amiibo by ID



```
POST https://connect.mindcloud.co/v2/universal/apps/amiiboAPI/actions/get-amiibo-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amiibo API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amiiboAPI/actions/get-amiibo-by-id/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amiiboAPI/actions/get-amiibo-by-id/run', {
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
| `id` | string | yes | Required 16-digit hexadecimal Amiibo ID, optionally 0x-prefixed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amiibo": {
        "amiiboSeries": "string",
        "character": "string",
        "gameSeries": "string",
        "head": "string",
        "image": "string",
        "name": "Ava Chen",
        "release": {
          "au": "2026-05-07T12:00:00.000Z",
          "eu": "2026-05-07T12:00:00.000Z",
          "jp": "2026-05-07T12:00:00.000Z",
          "na": "2026-05-07T12:00:00.000Z"
        },
        "tail": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amiibo` | object | Native AmiiboAPI result envelope. |
| `amiibo.amiiboSeries` | string | Amiibo series. |
| `amiibo.character` | string | Character. |
| `amiibo.gameSeries` | string | Game series. |
| `amiibo.head` | string | 8-digit hexadecimal head identifier. |
| `amiibo.image` | string | Provider image URL. |
| `amiibo.name` | string | Amiibo name. |
| `amiibo.release.au` | date | Australia release date, if known. |
| `amiibo.release.eu` | date | Europe release date, if known. |
| `amiibo.release.jp` | date | Japan release date, if known. |
| `amiibo.release.na` | date | North America release date, if known. |
| `amiibo.tail` | string | 8-digit hexadecimal tail identifier. |
| `amiibo.type` | string | Amiibo type. |

## Native endpoint

Through the native Amiibo API API, this operation is `GET /api/amiibo/` (base URL `https://amiiboapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-amiibo-by-id.md) for the provider-specific parameters and requirements.

