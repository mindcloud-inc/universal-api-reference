# Acumatica: Create Employee



```
POST https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/create-employee
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Acumatica `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/create-employee" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "$CONNECTION_ID"
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v1/universal/acumatica/latest/actions/create-employee', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as JSON body fields ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactInfo` | object | no |  |
| `contactInfo.firstName` | object | no |  |
| `contactInfo.firstName.value` | string | no |  |
| `contactInfo.lastName` | object | no |  |
| `contactInfo.lastName.value` | string | no |  |
| `status` | object | no |  |
| `employeeSettings` | object | no |  |
| `status.value` | string | no |  |
| `employeeSettings.branchId` | object | no |  |
| `employeeSettings.branchId.value` | string | no |  |
| `employeeSettings.calendar` | object | no |  |
| `employeeSettings.calendar.value` | string | no |  |
| `employeeSettings.currencyId` | object | no |  |
| `employeeSettings.currencyId.value` | string | no |  |
| `employeeSettings.currencyRateTypeId` | object | no |  |
| `employeeSettings.currencyRateTypeId.value` | string | no |  |
| `employeeSettings.departmentId` | object | no |  |
| `employeeSettings.departmentId.value` | string | no |  |
| `employeeSettings.employeeClass` | object | no |  |
| `employeeSettings.employeeClass.value` | string | no |  |
| `financialSettings` | object | no |  |
| `financialSettings.apAccount` | object | no |  |
| `financialSettings.apAccount.value` | string | no |  |
| `financialSettings.apSubaccount` | object | no |  |
| `financialSettings.apSubaccount.value` | string | no |  |
| `financialSettings.cashAccount` | object | no |  |
| `financialSettings.cashAccount.value` | string | no |  |
| `financialSettings.expenseAccount` | object | no |  |
| `financialSettings.expenseAccount.value` | string | no |  |
| `financialSettings.expenseSubaccount` | object | no |  |
| `financialSettings.expenseSubaccount.value` | string | no |  |
| `financialSettings.paymentMethod` | object | no |  |
| `financialSettings.paymentMethod.value` | string | no |  |
| `financialSettings.prepaymentAccount` | object | no |  |
| `financialSettings.prepaymentAccount.value` | string | no |  |
| `financialSettings.prepaymentSubaccount` | object | no |  |
| `financialSettings.prepaymentSubaccount.value` | string | no |  |
| `financialSettings.salesAccount` | object | no |  |
| `financialSettings.salesAccount.value` | string | no |  |
| `financialSettings.salesSubaccount` | object | no |  |
| `financialSettings.salesSubaccount.value` | string | no |  |
| `financialSettings.taxZone` | object | no |  |
| `financialSettings.taxZone.value` | string | no |  |
| `financialSettings.terms` | object | no |  |
| `financialSettings.terms.value` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Acumatica API returns.

## Native endpoint

Through the native Acumatica API, this operation is `PUT /entity/{{credentials.endpointName}}/{{credentials.endpointVersion}}/Employee` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-employee.md) for the provider-specific parameters and requirements.

