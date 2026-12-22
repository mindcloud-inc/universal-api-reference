# Contentful: Activate content type



```
POST https://connect.mindcloud.co/v2/universal/apps/contentful/actions/activate-content-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Contentful `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contentful/actions/activate-content-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contentful/actions/activate-content-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contentTypeId` | string | no |  |
| `environmentId` | string | no |  |
| `spaceId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "displayField": "string",
      "fields": [
        {
          "id": "string",
          "name": "Ava Chen",
          "type": "string"
        }
      ],
      "name": "Ava Chen",
      "sys": {
        "firstPublishedAt": "2026-05-07T12:00:00.000Z",
        "publishedAt": "2026-05-07T12:00:00.000Z",
        "publishedCounter": 1,
        "publishedVersion": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `displayField` | string |  |
| `fields[].id` | string |  |
| `fields[].name` | string |  |
| `fields[].type` | string |  |
| `name` | string |  |
| `sys.firstPublishedAt` | date |  |
| `sys.publishedAt` | date |  |
| `sys.publishedCounter` | number |  |
| `sys.publishedVersion` | number |  |

## Native endpoint

Through the native Contentful API, this operation is `PUT /spaces/:spaceId/environments/:environmentId/content_types/:contentTypeId/published` (base URL `https://api.contentful.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/activate-content-type.md) for the provider-specific parameters and requirements.

