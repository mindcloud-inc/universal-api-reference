# Whattime: Update Availability



```
POST https://connect.mindcloud.co/v2/universal/apps/whattime/actions/update-availability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Whattime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whattime/actions/update-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "code": "string",
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whattime/actions/update-availability/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "code": "string",
      "name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | yes | Resource Code |
| `user` | string | no | User uri |
| `name` | string | yes | 이름 |
| `timeZone` | string | no | 타임존 |
| `default` | boolean | no | 기본 여부 |
| `rules[]` | array<object> | no | 요일별 가능한 시간 |
| `overrides[]` | array<object> | no | 가능한 시간 예외 날짜 |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "default": true,
      "name": "Ava Chen",
      "overrides": {
        "_destroy": true,
        "date": "2026-05-07T12:00:00.000Z",
        "intervals": {
          "end": "string",
          "start": "string"
        },
        "name": "Ava Chen"
      },
      "rules": {
        "end": "string",
        "start": "string",
        "wday": 1
      },
      "time_zone": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "uri": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `created_at` | date |  |
| `default` | boolean |  |
| `name` | string |  |
| `overrides` | array<object> |  |
| `overrides._destroy` | boolean |  |
| `overrides.date` | date |  |
| `overrides.intervals` | array<object> |  |
| `overrides.intervals.end` | string |  |
| `overrides.intervals.start` | string |  |
| `overrides.name` | string |  |
| `rules` | array<object> |  |
| `rules.end` | string |  |
| `rules.start` | string |  |
| `rules.wday` | number |  |
| `time_zone` | string |  |
| `updated_at` | date |  |
| `uri` | string |  |

## Native endpoint

Through the native Whattime API, this operation is `PUT /availabilities/:code` (base URL `https://api.whattime.co.kr/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-availability.md) for the provider-specific parameters and requirements.

