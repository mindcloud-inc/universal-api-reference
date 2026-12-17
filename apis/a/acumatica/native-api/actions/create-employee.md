# Create Employee with Acumatica

## Endpoint

- **Method:** `PUT`
- **Path:** `/entity/{endpointName}/{endpointVersion}/Employee`
- **Base URL:** `{uRL}`
- **Official documentation:** [Create Employee](https://beacon.acumatica.com/r/Integration-Development-Guide/REST-API-Examples/Employee/Create-an-Employee)

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `ContactInfo` | body | `object` | no |
| `ContactInfo.ContactInfo.FirstName` | body | `object` | no |
| `ContactInfo.ContactInfo.LastName` | body | `object` | no |
| `ContactInfo.FirstName.ContactInfo.FirstName.value` | body | `string` | no |
| `ContactInfo.LastName.ContactInfo.LastName.value` | body | `string` | no |
| `Status` | body | `object` | no |
| `EmployeeSettings` | body | `object` | no |
| `Status.Status.value` | body | `string` | no |
| `EmployeeSettings.BranchID.EmployeeSettings.BranchID.value` | body | `string` | no |
| `EmployeeSettings.Calendar.EmployeeSettings.Calendar.value` | body | `string` | no |
| `EmployeeSettings.CurrencyID.EmployeeSettings.CurrencyID.value` | body | `string` | no |
| `EmployeeSettings.CurrencyRateTypeID.EmployeeSettings.CurrencyRateTypeID.value` | body | `string` | no |
| `EmployeeSettings.DepartmentID.EmployeeSettings.DepartmentID.value` | body | `string` | no |
| `EmployeeSettings.EmployeeClass.EmployeeSettings.EmployeeClass.value` | body | `string` | no |
| `EmployeeSettings.EmployeeSettings.BranchID` | body | `object` | no |
| `EmployeeSettings.EmployeeSettings.Calendar` | body | `object` | no |
| `EmployeeSettings.EmployeeSettings.CurrencyID` | body | `object` | no |
| `EmployeeSettings.EmployeeSettings.CurrencyRateTypeID` | body | `object` | no |
| `EmployeeSettings.EmployeeSettings.DepartmentID` | body | `object` | no |
| `EmployeeSettings.EmployeeSettings.EmployeeClass` | body | `object` | no |
| `FinancialSettings` | body | `object` | no |
| `FinancialSettings.APAccount.FinancialSettings.APAccount.value` | body | `string` | no |
| `FinancialSettings.APSubaccount.FinancialSettings.APSubaccount.value` | body | `string` | no |
| `FinancialSettings.CashAccount.FinancialSettings.CashAccount.value` | body | `string` | no |
| `FinancialSettings.ExpenseAccount.FinancialSettings.ExpenseAccount.value` | body | `string` | no |
| `FinancialSettings.ExpenseSubaccount.FinancialSettings.ExpenseSubaccount.value` | body | `string` | no |
| `FinancialSettings.FinancialSettings.APAccount` | body | `object` | no |
| `FinancialSettings.FinancialSettings.APSubaccount` | body | `object` | no |
| `FinancialSettings.FinancialSettings.CashAccount` | body | `object` | no |
| `FinancialSettings.FinancialSettings.ExpenseAccount` | body | `object` | no |
| `FinancialSettings.FinancialSettings.ExpenseSubaccount` | body | `object` | no |
| `FinancialSettings.FinancialSettings.PaymentMethod` | body | `object` | no |
| `FinancialSettings.FinancialSettings.PrepaymentAccount` | body | `object` | no |
| `FinancialSettings.FinancialSettings.PrepaymentSubaccount` | body | `object` | no |
| `FinancialSettings.FinancialSettings.SalesAccount` | body | `object` | no |
| `FinancialSettings.FinancialSettings.SalesSubaccount` | body | `object` | no |
| `FinancialSettings.FinancialSettings.TaxZone` | body | `object` | no |
| `FinancialSettings.FinancialSettings.Terms` | body | `object` | no |
| `FinancialSettings.PaymentMethod.FinancialSettings.PaymentMethod.value` | body | `string` | no |
| `FinancialSettings.PrepaymentAccount.FinancialSettings.PrepaymentAccount.value` | body | `string` | no |
| `FinancialSettings.PrepaymentSubaccount.FinancialSettings.PrepaymentSubaccount.value` | body | `string` | no |
| `FinancialSettings.SalesAccount.FinancialSettings.SalesAccount.value` | body | `string` | no |
| `FinancialSettings.SalesSubaccount.FinancialSettings.SalesSubaccount.value` | body | `string` | no |
| `FinancialSettings.TaxZone.FinancialSettings.TaxZone.value` | body | `string` | no |
| `FinancialSettings.Terms.FinancialSettings.Terms.value` | body | `string` | no |
