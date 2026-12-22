# Farmbrite: Create plot

Creates a new plot in Farmbrite.

```
POST https://connect.mindcloud.co/v2/universal/apps/farmbrite/actions/create-plot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Farmbrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/farmbrite/actions/create-plot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "title": "string",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/farmbrite/actions/create-plot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "title": "string",
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `title` | string | yes |  |
| `type` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "electronicId": "string",
      "estimatedValue": "string",
      "grazingRestDays": "string",
      "id": "string",
      "internalId": "string",
      "layoutType": "string",
      "lightProfile": "string",
      "size": "string",
      "status": "string",
      "title": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `description` | string |  |
| `electronicId` | string |  |
| `estimatedValue` | string |  |
| `grazingRestDays` | string |  |
| `id` | string |  |
| `internalId` | string |  |
| `layoutType` | string |  |
| `lightProfile` | string |  |
| `size` | string |  |
| `status` | string |  |
| `title` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Farmbrite API, this operation is `POST /plots` (base URL `https://api.farmbrite.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-plot.md) for the provider-specific parameters and requirements.

