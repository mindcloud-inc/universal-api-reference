# MyHR: Get Employee Expense Note



```
POST https://connect.mindcloud.co/v2/universal/apps/myHR/actions/get-employee-expense-note/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MyHR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myHR/actions/get-employee-expense-note/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "employeeExpenseNotePid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myHR/actions/get-employee-expense-note/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "employeeExpenseNotePid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `employeeExpenseNotePid` | string | yes | The employee expense note PID. |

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
        "isPartial": true,
        "object": "string",
        "pid": "string"
      },
      "employeeExpenseNoteExpenses": [
        {
          "amount": "string",
          "creationDate": "string",
          "dateCreation": "string",
          "dateLastAction": "string",
          "object": "string",
          "pid": "string"
        }
      ],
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
| `employee.isPartial` | boolean |  |
| `employee.object` | string |  |
| `employee.pid` | string |  |
| `employeeExpenseNoteExpenses[].amount` | string |  |
| `employeeExpenseNoteExpenses[].creationDate` | string |  |
| `employeeExpenseNoteExpenses[].dateCreation` | string |  |
| `employeeExpenseNoteExpenses[].dateLastAction` | string |  |
| `employeeExpenseNoteExpenses[].object` | string |  |
| `employeeExpenseNoteExpenses[].pid` | string |  |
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

Through the native MyHR API, this operation is `GET /employee_expense_notes/:employee_expense_note_pid` (base URL `https://mindcloud.myhr.lu/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-employee-expense-note.md) for the provider-specific parameters and requirements.

