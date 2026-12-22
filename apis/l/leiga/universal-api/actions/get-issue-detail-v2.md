# Leiga: Get Issue Detail V2

Retrieves detailed issue information from Leiga.

```
POST https://connect.mindcloud.co/v2/universal/apps/leiga/actions/get-issue-detail-v2/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leiga `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leiga/actions/get-issue-detail-v2/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leiga/actions/get-issue-detail-v2/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Issue ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createBy": {},
      "createTime": 1,
      "fields": {},
      "id": 1,
      "issueNumber": "string",
      "issueType": {},
      "multiFields": {},
      "projectId": 1,
      "singleFields": {},
      "updateBy": {},
      "updateTime": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createBy` | object |  |
| `createTime` | number |  |
| `fields` | object |  |
| `id` | number |  |
| `issueNumber` | string |  |
| `issueType` | object |  |
| `multiFields` | object |  |
| `projectId` | number |  |
| `singleFields` | object |  |
| `updateBy` | object |  |
| `updateTime` | number |  |

## Native endpoint

Through the native Leiga API, this operation is `GET /issue/v2/get` (base URL `https://app.leiga.com/openapi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-issue-detail-v2.md) for the provider-specific parameters and requirements.

