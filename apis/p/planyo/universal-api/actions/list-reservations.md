# Planyo: List Reservations

Retrieves reservations from Planyo.

```
POST https://connect.mindcloud.co/v2/universal/apps/planyo/actions/list-reservations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Planyo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planyo/actions/list-reservations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startTime": "string",
    "endTime": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planyo/actions/list-reservations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startTime": "string",
      "endTime": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startTime` | string | yes |  |
| `endTime` | string | yes |  |
| `resourceId` | number | no |  |
| `detailLevel` | number | no |  |
| `page` | number | no |  |
| `userId` | number | no |  |
| `userEmail` | string | no |  |
| `sort` | string | no |  |
| `sortReverse` | boolean | no |  |
| `requiredStatus` | number | no |  |
| `excludedStatus` | number | no |  |
| `modifiedSince` | string | no |  |
| `listByCreationDate` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results` | array<object> |  |

## Native endpoint

Through the native Planyo API, this operation is `GET /` (base URL `https://www.planyo.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-reservations.md) for the provider-specific parameters and requirements.

