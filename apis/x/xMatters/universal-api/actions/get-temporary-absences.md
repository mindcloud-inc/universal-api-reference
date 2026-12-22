# xMatters: Get temporary absences

Retrieves temporary absences from your xMatters instance.

```
POST https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-temporary-absences/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a xMatters `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-temporary-absences/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xMatters/actions/get-temporary-absences/run', {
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
| `groups` | string | no |  |
| `member` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "data": [
        {
          "absenceType": "string",
          "end": "2026-05-07T12:00:00.000Z",
          "group": {
            "id": "string",
            "links": {
              "self": "https://example.com"
            },
            "recipientType": "string",
            "status": "string",
            "targetName": "Ava Chen"
          },
          "id": "string",
          "links": {
            "self": "https://example.com"
          },
          "member": {
            "firstName": "Ava",
            "id": "string",
            "lastName": "Chen",
            "links": {
              "self": "https://example.com"
            },
            "recipientType": "string",
            "status": "string",
            "targetName": "Ava Chen"
          },
          "replacement": {
            "firstName": "Ava",
            "id": "string",
            "lastName": "Chen",
            "links": {
              "self": "https://example.com"
            },
            "recipientType": "string",
            "status": "string",
            "targetName": "Ava Chen"
          },
          "start": "2026-05-07T12:00:00.000Z"
        }
      ],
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
| `data[].absenceType` | string |  |
| `data[].end` | date |  |
| `data[].group.id` | string |  |
| `data[].group.links.self` | string |  |
| `data[].group.recipientType` | string |  |
| `data[].group.status` | string |  |
| `data[].group.targetName` | string |  |
| `data[].id` | string |  |
| `data[].links.self` | string |  |
| `data[].member.firstName` | string |  |
| `data[].member.id` | string |  |
| `data[].member.lastName` | string |  |
| `data[].member.links.self` | string |  |
| `data[].member.recipientType` | string |  |
| `data[].member.status` | string |  |
| `data[].member.targetName` | string |  |
| `data[].replacement.firstName` | string |  |
| `data[].replacement.id` | string |  |
| `data[].replacement.lastName` | string |  |
| `data[].replacement.links.self` | string |  |
| `data[].replacement.recipientType` | string |  |
| `data[].replacement.status` | string |  |
| `data[].replacement.targetName` | string |  |
| `data[].start` | date |  |
| `total` | number |  |

## Native endpoint

Through the native xMatters API, this operation is `GET temporary-absences` (base URL `https://mindcloud.xmatters.com/api/xm/1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-temporary-absences.md) for the provider-specific parameters and requirements.

