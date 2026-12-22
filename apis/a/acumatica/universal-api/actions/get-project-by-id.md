# Acumatica: Get Project by ID



```
POST https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/get-project-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Acumatica `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/get-project-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/acumatica/actions/get-project-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `select` | string | no | Comma-separated fields. For project dates, manager and billing rule, include ProjectID,ProjectProperties,BillingAndAllocationSettings and expand both linked entities. Default: `Attributes `. Example: `ProjectID,ProjectProperties,BillingAndAllocationSettings`. |
| `expand` | string | no | Comma-separated linked entities. Expand ProjectProperties for StartDate, EndDate and ProjectManager. Expand BillingAndAllocationSettings for BillingRule. Include both in select when restricting fields. Example: `ProjectProperties,BillingAndAllocationSettings`. |
| `projectId` | string | yes | The ID of a project to retrieve. Provided when you list Projects. Use the links.self property. Example: /entity/Default/23.200.001/Project/e7d81cfc-f596-ef11-8361-0646c1159ab3 |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assets": {
        "value": 1
      },
      "attributes": [
        {
          "attributeDescription": {
            "value": "string"
          },
          "attributeID": {
            "value": "string"
          },
          "id": "string",
          "Links": {
            "files:put": "https://example.com"
          },
          "note": {},
          "refNoteID": {
            "value": "string"
          },
          "required": {
            "value": true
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
        "billingRule": {
          "value": "string"
        }
      },
      "customer": {
        "value": "string"
      },
      "description": {
        "value": "string"
      },
      "expenses": {
        "value": 1
      },
      "hold": {
        "value": true
      },
      "id": "string",
      "income": {
        "value": 1
      },
      "lastModifiedDateTime": {
        "value": "string"
      },
      "liabilities": {
        "value": 1
      },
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
      "projectTemplateID": {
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
| `assets.value` | number |  |
| `attributes[].attributeDescription.value` | string |  |
| `attributes[].attributeID.value` | string |  |
| `attributes[].id` | string |  |
| `attributes[].Links.files:put` | string |  |
| `attributes[].note` | object |  |
| `attributes[].refNoteID.value` | string |  |
| `attributes[].required.value` | boolean |  |
| `attributes[].rowNumber` | number |  |
| `attributes[].value.value` | string |  |
| `attributes[].valueDescription.value` | string |  |
| `billingAndAllocationSettings.billingRule.value` | string |  |
| `customer.value` | string |  |
| `description.value` | string |  |
| `expenses.value` | number |  |
| `hold.value` | boolean |  |
| `id` | string |  |
| `income.value` | number |  |
| `lastModifiedDateTime.value` | string |  |
| `liabilities.value` | number |  |
| `Links.files:put` | string |  |
| `Links.self` | string |  |
| `note.value` | string |  |
| `projectID.value` | string |  |
| `projectProperties.endDate.value` | string | Project end date. Expand ProjectProperties. |
| `projectProperties.projectManager.value` | string | Assigned project manager. Expand ProjectProperties. |
| `projectProperties.startDate.value` | string | Project start date. Expand ProjectProperties. |
| `projectTemplateID.value` | string |  |
| `rowNumber` | number |  |
| `status.value` | string |  |

## Native endpoint

Through the native Acumatica API, this operation is `GET /:projectId` (base URL `{{credentials.uRL}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-by-id.md) for the provider-specific parameters and requirements.

