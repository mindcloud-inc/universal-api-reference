# Leiga: Get Issue Field Detail

Retrieves issue field details from Leiga.

```
POST https://connect.mindcloud.co/v2/universal/apps/leiga/actions/get-issue-field-detail/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leiga `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leiga/actions/get-issue-field-detail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "issueTypeId": 1,
    "projectId": 1,
    "fieldCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leiga/actions/get-issue-field-detail/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "issueTypeId": 1,
      "projectId": 1,
      "fieldCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `issueTypeId` | number | yes | Issue Type ID |
| `projectId` | number | yes | Project ID |
| `fieldCode` | string | yes | Field Code |

## Response

```json
{
  "success": true,
  "data": [
    {
      "controlCode": "string",
      "customFieldId": 1,
      "customFieldName": "Ava Chen",
      "fieldCode": "string",
      "fieldDescription": "string",
      "multipleChoice": true,
      "options": [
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
| `controlCode` | string |  |
| `customFieldId` | number |  |
| `customFieldName` | string |  |
| `fieldCode` | string |  |
| `fieldDescription` | string |  |
| `multipleChoice` | boolean |  |
| `options` | array<object> |  |

## Native endpoint

Through the native Leiga API, this operation is `GET /issue/issue-field-info` (base URL `https://app.leiga.com/openapi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-issue-field-detail.md) for the provider-specific parameters and requirements.

