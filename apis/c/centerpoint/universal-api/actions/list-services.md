# Centerpoint: List Services



```
POST https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/list-services/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Centerpoint `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/list-services/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/list-services/run', {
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
| `updatedAfter` | string | no | Example: 2025-01-13 10:00:00 |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fields[productions]` | string | no | Optional fields productions query parameter. |
| `fields[properties]` | string | no | Optional fields properties query parameter. |
| `fields[buildingDivisions]` | string | no | Optional fields building divisions query parameter. |
| `fields[companies]` | string | no | Optional fields companies query parameter. |
| `fields[profiles]` | string | no | Optional fields profiles query parameter. |
| `fields[employees]` | string | no | Optional fields employees query parameter. |
| `fields[locations]` | string | no | Optional fields locations query parameter. |
| `fields[subcontractorProfiles]` | string | no | Optional fields subcontractor profiles query parameter. |
| `fields[workflowStages]` | string | no | Optional fields workflow stages query parameter. |
| `include` | string | no | Optional include query parameter. Default: `workflowStage`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "archivedAt": {},
        "billedCompanyId": 1,
        "billedProfileId": {},
        "closedAt": {},
        "combinedInvoiceOptions": {
          "profitPerHour": 1,
          "view": "string"
        },
        "completedAt": {},
        "cost": 1,
        "createdAt": "string",
        "custom": {
          "biddueprojected": {},
          "billinginfo": {},
          "billinginfoline": {},
          "customerworkorder": {},
          "isthisabudgetedjob": {},
          "nationalaccountrepname": {},
          "probability": {},
          "salesforcejobnumber": {},
          "teamschannellink": {},
          "technicianqualitycontrol": {},
          "typeofproject": {}
        },
        "customWithLabels": {
          "bidDueProjected": {},
          "billingInfoLine1": {},
          "billingInfoLine2": {},
          "customerWorkOrder#": {},
          "isThisABudgetedJob?": {},
          "nationalAccountRepName": {},
          "probability%": {},
          "salesforceJobNumber": {},
          "teamsChannelLink": {},
          "technicianQualityControl": {},
          "typeOfProject": {}
        },
        "deletedAt": {},
        "description": "string",
        "displayStatus": "string",
        "domain": "string",
        "dueAt": {},
        "dueDate": {},
        "dueDateHasTime": true,
        "endDate": {},
        "estimatedStartDate": {},
        "estimatorId": {},
        "exportStatus": "string",
        "forecasted": "string",
        "forecastedAt": {},
        "heldAt": {},
        "importId": {},
        "invoicedAt": {},
        "invoicePurchaseOrder": {},
        "isApprovalRequired": {},
        "laborTravelTotal": 1,
        "latestPaidDate": {},
        "latestStageTransitionedAt": "string",
        "leadDeadAt": {},
        "leadOpenedAt": "string",
        "leadPendingAt": "string",
        "leadQuotedAt": "string",
        "leadSoldAt": "string",
        "leadTypeId": {},
        "materialTotal": 1,
        "name": "Ava Chen",
        "nameNumber": {},
        "namePrefix": {},
        "openedAt": {},
        "opportunityType": "string",
        "options": {
          "originalContractAmount": 1
        },
        "price": 1,
        "profileId": 1,
        "projectedCloseDate": {},
        "propertyId": 1,
        "propertyName": "Ava Chen",
        "recentActivity": "string",
        "scheduledAt": {},
        "startDate": {},
        "startedAt": {},
        "startTime": {},
        "status": "string",
        "totalInvoiced": 1,
        "type": {},
        "updatedAt": "string",
        "workProfileId": {},
        "workRate": 1,
        "workType": {}
      },
      "id": "string",
      "relationships": {
        "workflowStage": {
          "data": {
            "id": "string",
            "type": "string"
          }
        }
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.archivedAt` | object |  |
| `attributes.billedCompanyId` | number |  |
| `attributes.billedProfileId` | object |  |
| `attributes.closedAt` | object |  |
| `attributes.combinedInvoiceOptions.profitPerHour` | number |  |
| `attributes.combinedInvoiceOptions.view` | string |  |
| `attributes.completedAt` | object |  |
| `attributes.cost` | number |  |
| `attributes.createdAt` | string |  |
| `attributes.custom.biddueprojected` | object |  |
| `attributes.custom.billinginfo` | object |  |
| `attributes.custom.billinginfoline` | object |  |
| `attributes.custom.customerworkorder` | object |  |
| `attributes.custom.isthisabudgetedjob` | object |  |
| `attributes.custom.nationalaccountrepname` | object |  |
| `attributes.custom.probability` | object |  |
| `attributes.custom.salesforcejobnumber` | object |  |
| `attributes.custom.teamschannellink` | object |  |
| `attributes.custom.technicianqualitycontrol` | object |  |
| `attributes.custom.typeofproject` | object |  |
| `attributes.customWithLabels.bidDueProjected` | object |  |
| `attributes.customWithLabels.billingInfoLine1` | object |  |
| `attributes.customWithLabels.billingInfoLine2` | object |  |
| `attributes.customWithLabels.customerWorkOrder#` | object |  |
| `attributes.customWithLabels.isThisABudgetedJob?` | object |  |
| `attributes.customWithLabels.nationalAccountRepName` | object |  |
| `attributes.customWithLabels.probability%` | object |  |
| `attributes.customWithLabels.salesforceJobNumber` | object |  |
| `attributes.customWithLabels.teamsChannelLink` | object |  |
| `attributes.customWithLabels.technicianQualityControl` | object |  |
| `attributes.customWithLabels.typeOfProject` | object |  |
| `attributes.deletedAt` | object |  |
| `attributes.description` | string |  |
| `attributes.displayStatus` | string |  |
| `attributes.domain` | string |  |
| `attributes.dueAt` | object |  |
| `attributes.dueDate` | object |  |
| `attributes.dueDateHasTime` | boolean |  |
| `attributes.endDate` | object |  |
| `attributes.estimatedStartDate` | object |  |
| `attributes.estimatorId` | object |  |
| `attributes.exportStatus` | string |  |
| `attributes.forecasted` | string |  |
| `attributes.forecastedAt` | object |  |
| `attributes.heldAt` | object |  |
| `attributes.importId` | object |  |
| `attributes.invoicedAt` | object |  |
| `attributes.invoicePurchaseOrder` | object |  |
| `attributes.isApprovalRequired` | object |  |
| `attributes.laborTravelTotal` | number |  |
| `attributes.latestPaidDate` | object |  |
| `attributes.latestStageTransitionedAt` | string |  |
| `attributes.leadDeadAt` | object |  |
| `attributes.leadOpenedAt` | string |  |
| `attributes.leadPendingAt` | string |  |
| `attributes.leadQuotedAt` | string |  |
| `attributes.leadSoldAt` | string |  |
| `attributes.leadTypeId` | object |  |
| `attributes.materialTotal` | number |  |
| `attributes.name` | string |  |
| `attributes.nameNumber` | object |  |
| `attributes.namePrefix` | object |  |
| `attributes.openedAt` | object |  |
| `attributes.opportunityType` | string |  |
| `attributes.options.originalContractAmount` | number |  |
| `attributes.price` | number |  |
| `attributes.profileId` | number |  |
| `attributes.projectedCloseDate` | object |  |
| `attributes.propertyId` | number |  |
| `attributes.propertyName` | string |  |
| `attributes.recentActivity` | string |  |
| `attributes.scheduledAt` | object |  |
| `attributes.startDate` | object |  |
| `attributes.startedAt` | object |  |
| `attributes.startTime` | object |  |
| `attributes.status` | string |  |
| `attributes.totalInvoiced` | number |  |
| `attributes.type` | object |  |
| `attributes.updatedAt` | string |  |
| `attributes.workProfileId` | object |  |
| `attributes.workRate` | number |  |
| `attributes.workType` | object |  |
| `id` | string |  |
| `relationships.workflowStage.data.id` | string |  |
| `relationships.workflowStage.data.type` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Centerpoint API, this operation is `GET services` (base URL `https://api.centerpointconnect.io/centerpoint/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-services.md) for the provider-specific parameters and requirements.

