# TMetric: Get Project Report



```
POST https://connect.mindcloud.co/v2/universal/apps/tMetric/actions/get-project-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TMetric `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tMetric/actions/get-project-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tMetric/actions/get-project-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | Workspace identifier. |
| `clientId` | number<number> | no | Optional list of client identifiers. Accepts multiple values in one string, delimited by `,`. |
| `endDate` | date | no | Report end date. |
| `includeDone` | boolean | no | Include done projects in the report. |
| `projectId` | number<number> | no | Optional list of project identifiers. Accepts multiple values in one string, delimited by `,`. |
| `startDate` | date | no | Report start date. |
| `teamId` | number<number> | no | Optional list of team identifiers. Accepts multiple values in one string, delimited by `,`. |
| `userId` | number<number> | no | Optional list of user identifiers. Accepts multiple values in one string, delimited by `,`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billableAmount": 1,
      "billableCurrency": "string",
      "billableSeconds": 1,
      "budget": {
        "spent": 1,
        "total": 1,
        "unit": "string"
      },
      "costAmount": 1,
      "costCurrency": "string",
      "project": {
        "client": {
          "iconUrl": "https://example.com",
          "id": 1,
          "name": "Ava Chen"
        },
        "iconUrl": "https://example.com",
        "id": 1,
        "invoiceMethod": "string",
        "isBillable": true,
        "name": "Ava Chen",
        "status": "string"
      },
      "totalSeconds": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billableAmount` | number |  |
| `billableCurrency` | string |  |
| `billableSeconds` | number |  |
| `budget.spent` | number |  |
| `budget.total` | number |  |
| `budget.unit` | string |  |
| `costAmount` | number |  |
| `costCurrency` | string |  |
| `project.client.iconUrl` | string |  |
| `project.client.id` | number |  |
| `project.client.name` | string |  |
| `project.iconUrl` | string |  |
| `project.id` | number |  |
| `project.invoiceMethod` | string |  |
| `project.isBillable` | boolean |  |
| `project.name` | string |  |
| `project.status` | string |  |
| `totalSeconds` | number |  |

## Native endpoint

Through the native TMetric API, this operation is `GET /accounts/:accountId/reports/projects` (base URL `https://app.tmetric.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-report.md) for the provider-specific parameters and requirements.

