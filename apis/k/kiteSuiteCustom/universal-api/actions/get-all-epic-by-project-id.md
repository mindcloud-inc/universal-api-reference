# Kite Suite: Get All epic by projectID



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-all-epic-by-project-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-all-epic-by-project-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-all-epic-by-project-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | project ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "activity": [
        "string"
      ],
      "assigneeID": "string",
      "attachment": "string",
      "description": "string",
      "epicName": "Ava Chen",
      "flag": "string",
      "labels": [
        "string"
      ],
      "listID": "string",
      "projectID": "string",
      "reporter": "string",
      "SN": "string",
      "subTask": "string",
      "voted": [
        "string"
      ],
      "watched": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | ID of the epic |
| `activity` | array | activity of epic |
| `assigneeID` | string | assignee to epic |
| `attachment` | string | array of attachment |
| `description` | string | Description of epic |
| `epicName` | string | summary of epic |
| `flag` | string | flag of this epic |
| `labels` | array | labels of this epic |
| `listID` | string | List ID of project |
| `projectID` | string | project ID of project |
| `reporter` | string | reporter of the this epic |
| `SN` | string | Serial Number of the epic |
| `subTask` | string | ID of sub epic |
| `voted` | array | array of voted user |
| `watched` | array | array of wached user |

## Native endpoint

Through the native Kite Suite API, this operation is `GET /api/v1/epic/project/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-epic-by-project-id.md) for the provider-specific parameters and requirements.

