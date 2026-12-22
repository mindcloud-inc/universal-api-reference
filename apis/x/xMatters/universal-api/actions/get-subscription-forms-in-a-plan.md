# xMatters: Get subscription forms in a plan

Retrieves subscription forms in a plan from your xMatters instance.

```
POST https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-subscription-forms-in-a-plan/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a xMatters `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-subscription-forms-in-a-plan/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-subscription-forms-in-a-plan/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `planId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "data": [
        {
          "created": "2026-05-07T12:00:00.000Z",
          "description": "string",
          "form": {
            "id": "string",
            "name": "Ava Chen"
          },
          "id": "string",
          "links": {
            "self": "https://example.com"
          },
          "name": "Ava Chen",
          "notificationDelay": 1,
          "oneWay": true,
          "plan": {
            "id": "string",
            "name": "Ava Chen"
          },
          "scope": "string",
          "subscribeOthers": true
        }
      ],
      "links": {
        "self": "https://example.com"
      },
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `data[].created` | date |  |
| `data[].description` | string |  |
| `data[].form.id` | string |  |
| `data[].form.name` | string |  |
| `data[].id` | string |  |
| `data[].links.self` | string |  |
| `data[].name` | string |  |
| `data[].notificationDelay` | number |  |
| `data[].oneWay` | boolean |  |
| `data[].plan.id` | string |  |
| `data[].plan.name` | string |  |
| `data[].scope` | string |  |
| `data[].subscribeOthers` | boolean |  |
| `links.self` | string |  |
| `total` | number |  |

## Native endpoint

Through the native xMatters API, this operation is `GET plans/{planId}/subscription-forms` (base URL `https://mindcloud.xmatters.com/api/xm/1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-subscription-forms-in-a-plan.md) for the provider-specific parameters and requirements.

