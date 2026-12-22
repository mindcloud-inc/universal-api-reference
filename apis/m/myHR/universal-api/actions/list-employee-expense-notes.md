# MyHR: List Employee Expense Notes



```
POST https://connect.mindcloud.co/v2/universal/apps/myHR/actions/list-employee-expense-notes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MyHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myHR/actions/list-employee-expense-notes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myHR/actions/list-employee-expense-notes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": "string",
      "creationDate": "string",
      "currency": "string",
      "dateCreation": "string",
      "dateLastAction": "string",
      "dateLastUpdate": "string",
      "employee": {
        "foreignKey": "string",
        "isPartial": true,
        "object": "string",
        "pid": "string"
      },
      "employeeExpenseNoteStatus": {
        "dateCreation": "string",
        "dateLastAction": "string",
        "object": "string",
        "pid": "string",
        "tag": "string"
      },
      "number": "string",
      "object": "string",
      "pid": "string",
      "status": "string",
      "year": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | string |  |
| `creationDate` | string |  |
| `currency` | string |  |
| `dateCreation` | string |  |
| `dateLastAction` | string |  |
| `dateLastUpdate` | string |  |
| `employee.foreignKey` | string |  |
| `employee.isPartial` | boolean |  |
| `employee.object` | string |  |
| `employee.pid` | string |  |
| `employeeExpenseNoteStatus.dateCreation` | string |  |
| `employeeExpenseNoteStatus.dateLastAction` | string |  |
| `employeeExpenseNoteStatus.object` | string |  |
| `employeeExpenseNoteStatus.pid` | string |  |
| `employeeExpenseNoteStatus.tag` | string |  |
| `number` | string |  |
| `object` | string |  |
| `pid` | string |  |
| `status` | string |  |
| `year` | string |  |

## Native endpoint

Through the native MyHR API, this operation is `GET /employee_expense_notes` (base URL `https://mindcloud.myhr.lu/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-employee-expense-notes.md) for the provider-specific parameters and requirements.

