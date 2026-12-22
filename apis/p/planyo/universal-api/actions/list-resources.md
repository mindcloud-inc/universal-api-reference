# Planyo: List Resources

Retrieves resources from Planyo.

```
POST https://connect.mindcloud.co/v2/universal/apps/planyo/actions/list-resources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Planyo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/planyo/actions/list-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/planyo/actions/list-resources/run', {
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
| `detailLevel` | number | no |  |
| `page` | number | no |  |
| `listPublishedOnly` | boolean | no |  |
| `listReservableOnly` | boolean | no |  |
| `listResourceTypes` | string | no |  |
| `adminId` | number | no |  |
| `geolocationRadius` | number | no |  |
| `resourceFilter` | string | no |  |
| `sort` | string | no |  |
| `siteId` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "maxPage": 1,
      "resourceCount": 1,
      "resources": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `maxPage` | number |  |
| `resourceCount` | number |  |
| `resources` | object |  |

## Native endpoint

Through the native Planyo API, this operation is `GET /` (base URL `https://www.planyo.com/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-resources.md) for the provider-specific parameters and requirements.

