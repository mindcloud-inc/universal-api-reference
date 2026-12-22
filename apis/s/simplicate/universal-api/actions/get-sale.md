# Simplicate: Get Sale



```
POST https://connect.mindcloud.co/v2/universal/apps/simplicate/actions/get-sale/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Simplicate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simplicate/actions/get-sale/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simplicate/actions/get-sale/run', {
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
| `id` | string | yes | The sale id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chanceToScore": 1,
      "created": "string",
      "createdAt": "string",
      "id": "string",
      "modified": "string",
      "myOrganizationProfileId": "string",
      "note": "string",
      "organization": {
        "id": "string",
        "name": "Ava Chen"
      },
      "organizationId": "string",
      "progress": {
        "chanceToScore": 1,
        "color": "string",
        "id": "string",
        "label": "string",
        "position": 1
      },
      "separateInvoiceRecipient": {
        "isSeparateInvoiceRecipient": true
      },
      "simplicateUrl": "https://example.com",
      "startDate": "string",
      "status": {
        "id": "string",
        "label": "string"
      },
      "statusUpdatedAt": "string",
      "subject": "string",
      "timelineEmailAddress": "ava@example.com",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chanceToScore` | number |  |
| `created` | string |  |
| `createdAt` | string |  |
| `id` | string |  |
| `modified` | string |  |
| `myOrganizationProfileId` | string |  |
| `note` | string |  |
| `organization.id` | string |  |
| `organization.name` | string |  |
| `organizationId` | string |  |
| `progress.chanceToScore` | number |  |
| `progress.color` | string |  |
| `progress.id` | string |  |
| `progress.label` | string |  |
| `progress.position` | number |  |
| `separateInvoiceRecipient.isSeparateInvoiceRecipient` | boolean |  |
| `simplicateUrl` | string |  |
| `startDate` | string |  |
| `status.id` | string |  |
| `status.label` | string |  |
| `statusUpdatedAt` | string |  |
| `subject` | string |  |
| `timelineEmailAddress` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Simplicate API, this operation is `GET /sales/sales/:id` (base URL `https://{{credentials.subdomain}}/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sale.md) for the provider-specific parameters and requirements.

