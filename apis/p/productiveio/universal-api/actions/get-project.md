# Productive.io: Get Project

Retrieves a project from your Productive.io account.

```
POST https://connect.mindcloud.co/v2/universal/apps/productiveio/actions/get-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Productive.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productiveio/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productiveio/actions/get-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Productive resource ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "archivedAt": "string",
        "createdAt": "string",
        "customFields": "string",
        "duplicationStatus": "string",
        "lastActivityAt": "string",
        "name": "Ava Chen",
        "number": "string",
        "pageCustomFieldsIds": "string",
        "pageCustomFieldsPositions": "string",
        "projectColorId": "string",
        "projectNumber": "string",
        "projectTypeId": 1,
        "sampleData": true,
        "taskCustomFieldsIds": "string",
        "taskCustomFieldsPositions": "string",
        "template": true
      },
      "id": "string",
      "relationships": {
        "company": {
          "meta": {
            "included": true
          }
        },
        "customFieldAttachments": {
          "meta": {
            "included": true
          }
        },
        "customFieldPeople": {
          "meta": {
            "included": true
          }
        },
        "lastActor": {
          "meta": {
            "included": true
          }
        },
        "organization": {
          "data": {
            "id": "string",
            "type": "string"
          }
        },
        "projectManager": {
          "meta": {
            "included": true
          }
        },
        "templateObject": {
          "meta": {
            "included": true
          }
        },
        "workflow": {
          "meta": {
            "included": true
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
| `attributes.archivedAt` | string |  |
| `attributes.createdAt` | string |  |
| `attributes.customFields` | string |  |
| `attributes.duplicationStatus` | string |  |
| `attributes.lastActivityAt` | string |  |
| `attributes.name` | string |  |
| `attributes.number` | string |  |
| `attributes.pageCustomFieldsIds` | string |  |
| `attributes.pageCustomFieldsPositions` | string |  |
| `attributes.projectColorId` | string |  |
| `attributes.projectNumber` | string |  |
| `attributes.projectTypeId` | number |  |
| `attributes.sampleData` | boolean |  |
| `attributes.taskCustomFieldsIds` | string |  |
| `attributes.taskCustomFieldsPositions` | string |  |
| `attributes.template` | boolean |  |
| `id` | string |  |
| `relationships.company.meta.included` | boolean |  |
| `relationships.customFieldAttachments.meta.included` | boolean |  |
| `relationships.customFieldPeople.meta.included` | boolean |  |
| `relationships.lastActor.meta.included` | boolean |  |
| `relationships.organization.data.id` | string |  |
| `relationships.organization.data.type` | string |  |
| `relationships.projectManager.meta.included` | boolean |  |
| `relationships.templateObject.meta.included` | boolean |  |
| `relationships.workflow.meta.included` | boolean |  |
| `type` | string |  |

## Native endpoint

Through the native Productive.io API, this operation is `GET /projects/{{id}}` (base URL `https://api.productive.io/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project.md) for the provider-specific parameters and requirements.

