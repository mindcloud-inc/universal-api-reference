# Placecats: Get Specific Cat Placeholder



```
POST https://connect.mindcloud.co/v2/universal/apps/placecats/actions/get-specific-cat-placeholder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Placecats `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/placecats/actions/get-specific-cat-placeholder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cat": "string",
    "width": 1,
    "height": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/placecats/actions/get-specific-cat-placeholder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cat": "string",
      "width": 1,
      "height": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cat` | string | yes | Required named-cat route value: neo, millie, millie_neo, neo_banana, neo_2, bella, poppy, or louie. |
| `width` | number | yes | Required image width in pixels. |
| `height` | number | yes | Required image height in pixels. |
| `fit` | string | no | Optional fit: cover (default), contain, fill, inside, or outside. |
| `position` | string | no | Optional crop position: center (default), top, bottom, left, or right. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<number> | Native platform Buffer byte sequence for the returned JPEG. |
| `type` | string | Native platform raw-response marker; runtime value is Buffer. |

## Native endpoint

Through the native Placecats API, this operation is `GET /:cat/:width/:height` (base URL `https://placecats.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-specific-cat-placeholder.md) for the provider-specific parameters and requirements.

