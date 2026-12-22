# SAP ERP (S/4HANA): List Business Partner Financial Reports

Retrieves financial reports for a business partner from SAP ERP (S/4HANA).

```
POST https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-business-partner-financial-reports/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SAP ERP (S/4HANA) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-business-partner-financial-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "businessPartner": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sAPERPS4HANA/actions/list-business-partner-financial-reports/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "businessPartner": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `businessPartner` | string | yes | Business partner identifier such as 11. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "BPCentralBankCountryRegion": "string",
      "BPCompanyRelationship": "string",
      "BPCrdtStandingReviewIsRequired": true,
      "BPCreditStandingReview": "string",
      "BPCreditStandingReviewDate": "2026-05-07T12:00:00.000Z",
      "BPGerAstRglnRestrictedAstQuota": "string",
      "BPGroupAssignmentCategory": "string",
      "BPHasCreditingRelief": true,
      "BPHasGroupAffiliation": true,
      "BPInvestInRstrcdAstIsAuthzd": true,
      "BPIsMonetaryFinInstitution": true,
      "BPIsMultimillionLoanRecipient": true,
      "BPIsNonResident": true,
      "BPLoanMonitoringIsRequired": true,
      "BPLoanReportingBorrowerNumber": "string",
      "BPLoanReportingCreditorNumber": "string",
      "BPLoanRptgBorrowerEntityNumber": "string",
      "BPNonResidencyStartDate": "2026-05-07T12:00:00.000Z",
      "BPOeNBIdentNumber": "string",
      "BPOeNBIdentNumberAssigned": "string",
      "BPOeNBInstituteNumber": "string",
      "BPOeNBTargetGroup": "string",
      "BPRiskGroupingDate": "2026-05-07T12:00:00.000Z",
      "BusinessPartner": "string",
      "BusinessPartnerBusinessPurpose": "string",
      "BusinessPartnerDebtorGroup": "string",
      "BusinessPartnerGroup": "string",
      "BusinessPartnerGroupName": "Ava Chen",
      "BusinessPartnerIsOeNBInstitute": true,
      "BusinessPartnerLegalEntity": "string",
      "BusinessPartnerLoanToManager": "string",
      "BusinessPartnerRiskGroup": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BPCentralBankCountryRegion` | string |  |
| `BPCompanyRelationship` | string |  |
| `BPCrdtStandingReviewIsRequired` | boolean |  |
| `BPCreditStandingReview` | string |  |
| `BPCreditStandingReviewDate` | date |  |
| `BPGerAstRglnRestrictedAstQuota` | string |  |
| `BPGroupAssignmentCategory` | string |  |
| `BPHasCreditingRelief` | boolean |  |
| `BPHasGroupAffiliation` | boolean |  |
| `BPInvestInRstrcdAstIsAuthzd` | boolean |  |
| `BPIsMonetaryFinInstitution` | boolean |  |
| `BPIsMultimillionLoanRecipient` | boolean |  |
| `BPIsNonResident` | boolean |  |
| `BPLoanMonitoringIsRequired` | boolean |  |
| `BPLoanReportingBorrowerNumber` | string |  |
| `BPLoanReportingCreditorNumber` | string |  |
| `BPLoanRptgBorrowerEntityNumber` | string |  |
| `BPNonResidencyStartDate` | date |  |
| `BPOeNBIdentNumber` | string |  |
| `BPOeNBIdentNumberAssigned` | string |  |
| `BPOeNBInstituteNumber` | string |  |
| `BPOeNBTargetGroup` | string |  |
| `BPRiskGroupingDate` | date |  |
| `BusinessPartner` | string |  |
| `BusinessPartnerBusinessPurpose` | string |  |
| `BusinessPartnerDebtorGroup` | string |  |
| `BusinessPartnerGroup` | string |  |
| `BusinessPartnerGroupName` | string |  |
| `BusinessPartnerIsOeNBInstitute` | boolean |  |
| `BusinessPartnerLegalEntity` | string |  |
| `BusinessPartnerLoanToManager` | string |  |
| `BusinessPartnerRiskGroup` | string |  |

## Native endpoint

Through the native SAP ERP (S/4HANA) API, this operation is `GET /A_BusinessPartner('{{businessPartner}}')/to_BPFinServicesReporting` (base URL `https://sandbox.api.sap.com/s4hanacloud/sap/opu/odata/sap/API_BUSINESS_PARTNER`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-business-partner-financial-reports.md) for the provider-specific parameters and requirements.

