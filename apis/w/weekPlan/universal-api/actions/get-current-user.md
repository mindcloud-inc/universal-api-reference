# Week Plan: Get Current User



```
POST https://connect.mindcloud.co/v2/universal/apps/weekPlan/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Week Plan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weekPlan/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "Day": 1,
    "Month": 1,
    "Timezone": 1,
    "TzName": "Ava Chen",
    "Year": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weekPlan/actions/get-current-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "Day": 1,
      "Month": 1,
      "Timezone": 1,
      "TzName": "Ava Chen",
      "Year": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `Day` | number | yes | Calendar day used by the Week Plan user endpoint. |
| `Month` | number | yes | Calendar month used by the Week Plan user endpoint. |
| `Timezone` | number | yes | Timezone offset in minutes used by the Week Plan user endpoint. |
| `TzName` | string | yes | IANA timezone name used by the Week Plan user endpoint. |
| `Year` | number | yes | Calendar year used by the Week Plan user endpoint. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ActionLists": [
        {}
      ],
      "Changes": [
        {}
      ],
      "GlobalFeatures": [
        "string"
      ],
      "User": {},
      "WeekPlanDto": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ActionLists` | array<object> |  |
| `Changes` | array<object> |  |
| `GlobalFeatures` | array<string> |  |
| `User` | object |  |
| `WeekPlanDto` | object |  |

## Native endpoint

Through the native Week Plan API, this operation is `GET users` (base URL `https://api.weekplan.net/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

