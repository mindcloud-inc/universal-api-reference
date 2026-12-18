# Acumatica: List Cases



```
GET https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/list-cases
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Acumatica `connectionId` ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/list-cases?connectionId=$CONNECTION_ID&limit=25&offset=0" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  limit: '25',
  offset: '0'
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/list-cases?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as query string parameters ([conventions](../arguments.md)).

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

