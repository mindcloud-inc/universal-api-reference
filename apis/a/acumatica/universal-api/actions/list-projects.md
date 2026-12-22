# Acumatica: List Projects



```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "wse": "string",
    "version": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/list-projects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "wse": "string",
      "version": "string"
    },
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
| `wse` | string | yes |  |
| `version` | string | yes |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `expand` | string | no | Comma-separated linked entities. Expand ProjectProperties for StartDate, EndDate and ProjectManager. Expand BillingAndAllocationSettings for BillingRule. Include both in select when restricting fields. Example: `ProjectProperties,BillingAndAllocationSettings`. |
| `select` | string | no | Comma-separated fields. For project dates, manager and billing rule, include ProjectID,ProjectProperties,BillingAndAllocationSettings and expand both linked entities. Example: `ProjectID,ProjectProperties,BillingAndAllocationSettings`. |
| `filter` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": [
        {
          "attributeDescription": {
            "value": "string"
          },
          "attributeID": {
            "value": "string"
          },
          "id": "string",
          "note": {},
          "refNoteID": {
            "value": "string"
          },
          "rowNumber": 1,
          "value": {
            "value": "string"
          },
          "valueDescription": {
            "value": "string"
          }
        }
      ],
      "billingAndAllocationSettings": {
        "allocationRule": {},
        "automaticallyReleaseARDocuments": {
          "value": true
        },
        "billingPeriod": {
          "value": "string"
        },
        "billingRule": {
          "value": "string"
        },
        "branch": {
          "value": "string"
        },
        "createProFormaOnBilling": {
          "value": true
        },
        "custom": {},
        "id": "string",
        "lastBillingDate": {
          "value": "string"
        },
        "nextBillingDate": {},
        "note": {},
        "rateTable": {
          "value": "string"
        },
        "retainage": {
          "value": 1
        },
        "rowNumber": 1,
        "runAllocationOnReleaseOfProjectTransactions": {
          "value": true
        },
        "terms": {
          "value": "string"
        },
        "useTMRevenueBudgetLimits": {
          "value": true
        }
      },
      "custom": {},
      "id": "string",
      "Links": {
        "files:put": "https://example.com",
        "self": "https://example.com"
      },
      "note": {
        "value": "string"
      },
      "projectID": {
        "value": "string"
      },
      "projectProperties": {
        "endDate": {
          "value": "string"
        },
        "projectManager": {
          "value": "string"
        },
        "startDate": {
          "value": "string"
        }
      },
      "rowNumber": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes[].attributeDescription.value` | string |  |
| `attributes[].attributeID.value` | string |  |
| `attributes[].id` | string |  |
| `attributes[].note` | object |  |
| `attributes[].refNoteID.value` | string |  |
| `attributes[].rowNumber` | number |  |
| `attributes[].value.value` | string |  |
| `attributes[].valueDescription.value` | string |  |
| `billingAndAllocationSettings.allocationRule` | object |  |
| `billingAndAllocationSettings.automaticallyReleaseARDocuments.value` | boolean |  |
| `billingAndAllocationSettings.billingPeriod.value` | string |  |
| `billingAndAllocationSettings.billingRule.value` | string |  |
| `billingAndAllocationSettings.branch.value` | string |  |
| `billingAndAllocationSettings.createProFormaOnBilling.value` | boolean |  |
| `billingAndAllocationSettings.custom` | object |  |
| `billingAndAllocationSettings.id` | string |  |
| `billingAndAllocationSettings.lastBillingDate.value` | string |  |
| `billingAndAllocationSettings.nextBillingDate` | object |  |
| `billingAndAllocationSettings.note` | object |  |
| `billingAndAllocationSettings.rateTable.value` | string |  |
| `billingAndAllocationSettings.retainage.value` | number |  |
| `billingAndAllocationSettings.rowNumber` | number |  |
| `billingAndAllocationSettings.runAllocationOnReleaseOfProjectTransactions.value` | boolean |  |
| `billingAndAllocationSettings.terms.value` | string |  |
| `billingAndAllocationSettings.useTMRevenueBudgetLimits.value` | boolean |  |
| `custom` | object |  |
| `id` | string |  |
| `Links.files:put` | string |  |
| `Links.self` | string |  |
| `note.value` | string |  |
| `projectID.value` | string |  |
| `projectProperties.endDate.value` | string | Project end date. Expand ProjectProperties. |
| `projectProperties.projectManager.value` | string | Assigned project manager. Expand ProjectProperties. |
| `projectProperties.startDate.value` | string | Project start date. Expand ProjectProperties. |
| `rowNumber` | number |  |

## Native endpoint

Through the native Acumatica API, this operation is `GET /entity/:wse/:version/Project` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-projects.md) for the provider-specific parameters and requirements.

