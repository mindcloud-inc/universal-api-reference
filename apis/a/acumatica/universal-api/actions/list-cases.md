# Acumatica: List Cases



```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-cases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-cases/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-cases/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `select` | string | no | Comma-separated entity fields to return. Example: `CaseID,Subject,Status,Priority,Owner`. |
| `expand` | string | no | Comma-separated detail or linked entities to expand. Example: `Activities,RelatedCases`. |
| `filter` | string | no | Acumatica OData filter expression used to qualify returned records. Example: `Status eq 'Open'`. |
| `custom` | string | no | Comma-separated fields outside the contract in View.Field format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billable": {
        "value": true
      },
      "billableOvertime": {
        "value": "string"
      },
      "billableTime": {
        "value": "string"
      },
      "businessAccount": {
        "value": "string"
      },
      "businessAccountName": {
        "value": "Ava Chen"
      },
      "caseID": {
        "value": "string"
      },
      "classID": {
        "value": "string"
      },
      "closingDate": {
        "value": "string"
      },
      "contactDisplayName": {
        "value": "Ava Chen"
      },
      "contactID": {
        "value": 1
      },
      "contract": {
        "value": "string"
      },
      "dateReported": {
        "value": "string"
      },
      "description": {
        "value": "string"
      },
      "id": "string",
      "initialResponse": {
        "value": "string"
      },
      "lastActivityDate": {
        "value": "string"
      },
      "lastIncomingActivity": {
        "value": "string"
      },
      "lastModifiedDateTime": {
        "value": "string"
      },
      "lastOutgoingActivity": {
        "value": "string"
      },
      "Links": {
        "files:put": "https://example.com",
        "self": "https://example.com"
      },
      "location": {
        "value": "string"
      },
      "manualOverride": {
        "value": true
      },
      "note": {
        "value": "string"
      },
      "noteID": {
        "value": "string"
      },
      "overtimeSpent": {
        "value": "string"
      },
      "owner": {
        "value": "string"
      },
      "ownerEmployeeName": {
        "value": "Ava Chen"
      },
      "priority": {
        "value": "string"
      },
      "reason": {
        "value": "string"
      },
      "resolutionTime": {
        "value": "string"
      },
      "rowNumber": 1,
      "severity": {
        "value": "string"
      },
      "sla": {
        "value": "string"
      },
      "status": {
        "value": "string"
      },
      "subject": {
        "value": "string"
      },
      "timeSpent": {
        "value": "string"
      },
      "workgroup": {
        "value": "string"
      },
      "workgroupDescription": {
        "value": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billable.value` | boolean |  |
| `billableOvertime.value` | string |  |
| `billableTime.value` | string |  |
| `businessAccount.value` | string |  |
| `businessAccountName.value` | string |  |
| `caseID.value` | string |  |
| `classID.value` | string |  |
| `closingDate.value` | string |  |
| `contactDisplayName.value` | string |  |
| `contactID.value` | number |  |
| `contract.value` | string |  |
| `dateReported.value` | string |  |
| `description.value` | string |  |
| `id` | string |  |
| `initialResponse.value` | string |  |
| `lastActivityDate.value` | string |  |
| `lastIncomingActivity.value` | string |  |
| `lastModifiedDateTime.value` | string |  |
| `lastOutgoingActivity.value` | string |  |
| `Links.files:put` | string |  |
| `Links.self` | string |  |
| `location.value` | string |  |
| `manualOverride.value` | boolean |  |
| `note.value` | string |  |
| `noteID.value` | string |  |
| `overtimeSpent.value` | string |  |
| `owner.value` | string |  |
| `ownerEmployeeName.value` | string |  |
| `priority.value` | string |  |
| `reason.value` | string |  |
| `resolutionTime.value` | string |  |
| `rowNumber` | number |  |
| `severity.value` | string |  |
| `sla.value` | string |  |
| `status.value` | string |  |
| `subject.value` | string |  |
| `timeSpent.value` | string |  |
| `workgroup.value` | string |  |
| `workgroupDescription.value` | string |  |

## Native endpoint

Through the native Acumatica API, this operation is `GET /entity/{{credentials.endpointName}}/{{credentials.endpointVersion}}/Case` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-cases.md) for the provider-specific parameters and requirements.

