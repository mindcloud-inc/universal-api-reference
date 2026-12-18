# Acumatica: List Employees



```
GET https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/list-employees
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Acumatica `connectionId` ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/list-employees?connectionId=$CONNECTION_ID&limit=25&offset=0" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  limit: '25',
  offset: '0'
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/list-employees?${params}`, {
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
| `select` | string | no | Comma-separated entity fields to return. Example: `EmployeeID,EmployeeName,Status`. |
| `expand` | string | no | Comma-separated detail or linked entities to expand. Example: `ContactInfo`. |
| `filter` | string | no | Acumatica OData filter expression used to qualify returned records. Example: `EmployeeID eq 'EP000001'`. |
| `custom` | string | no | Comma-separated fields outside the contract in View.Field format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "employeeID": {
        "value": "string"
      },
      "employeeName": {
        "value": "Ava Chen"
      },
      "id": "string",
      "lastModifiedDateTime": {
        "value": "string"
      },
      "Links": {
        "files:put": "https://example.com",
        "self": "https://example.com"
      },
      "note": {
        "value": "string"
      },
      "rowNumber": 1,
      "status": {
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
| `employeeID.value` | string |  |
| `employeeName.value` | string |  |
| `id` | string |  |
| `lastModifiedDateTime.value` | string |  |
| `Links.files:put` | string |  |
| `Links.self` | string |  |
| `note.value` | string |  |
| `rowNumber` | number |  |
| `status.value` | string |  |

## Native endpoint

Through the native Acumatica API, this operation is `GET /entity/{{credentials.endpointName}}/{{credentials.endpointVersion}}/Employee` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-employees.md) for the provider-specific parameters and requirements.

