# Grist: Get Organization

Retrieves an organization from Grist.

```
POST https://connect.mindcloud.co/v2/universal/apps/grist/actions/get-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grist/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": "current"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grist/actions/get-organization/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": "current"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgId` | list<number> | yes | Organization ID Default: `current`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "access": "string",
      "billingAccount": {
        "externalId": {},
        "externalOptions": {},
        "features": {},
        "id": 1,
        "individual": true,
        "inGoodStanding": true,
        "isManager": true,
        "paid": true,
        "paymentLink": {},
        "product": {
          "features": {
            "baseMaxApiUnitsPerDocumentPerDay": 1,
            "baseMaxAssistantCalls": 1,
            "baseMaxAttachmentsBytesPerDocument": 1,
            "baseMaxDataSizePerDocument": 1,
            "baseMaxRowsPerDocument": 1,
            "gracePeriodDays": 1,
            "maxAttachmentsBytesPerOrg": 1,
            "maxSharesPerDoc": 1,
            "maxSharesPerWorkspace": 1,
            "snapshotWindow": {
              "count": 1,
              "unit": "string"
            },
            "workspaces": true
          },
          "id": 1,
          "name": "Ava Chen"
        },
        "status": {},
        "stripePlanId": {}
      },
      "createdAt": "string",
      "domain": "string",
      "host": {},
      "id": 1,
      "name": "Ava Chen",
      "owner": {
        "createdAt": "string",
        "id": 1,
        "name": "Ava Chen",
        "picture": {},
        "ref": "string",
        "type": "string"
      },
      "updatedAt": "string",
      "userOrgPrefs": {
        "showGristTour": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `access` | string |  |
| `billingAccount.externalId` | object |  |
| `billingAccount.externalOptions` | object |  |
| `billingAccount.features` | object |  |
| `billingAccount.id` | number |  |
| `billingAccount.individual` | boolean |  |
| `billingAccount.inGoodStanding` | boolean |  |
| `billingAccount.isManager` | boolean |  |
| `billingAccount.paid` | boolean |  |
| `billingAccount.paymentLink` | object |  |
| `billingAccount.product.features.baseMaxApiUnitsPerDocumentPerDay` | number |  |
| `billingAccount.product.features.baseMaxAssistantCalls` | number |  |
| `billingAccount.product.features.baseMaxAttachmentsBytesPerDocument` | number |  |
| `billingAccount.product.features.baseMaxDataSizePerDocument` | number |  |
| `billingAccount.product.features.baseMaxRowsPerDocument` | number |  |
| `billingAccount.product.features.gracePeriodDays` | number |  |
| `billingAccount.product.features.maxAttachmentsBytesPerOrg` | number |  |
| `billingAccount.product.features.maxSharesPerDoc` | number |  |
| `billingAccount.product.features.maxSharesPerWorkspace` | number |  |
| `billingAccount.product.features.snapshotWindow.count` | number |  |
| `billingAccount.product.features.snapshotWindow.unit` | string |  |
| `billingAccount.product.features.workspaces` | boolean |  |
| `billingAccount.product.id` | number |  |
| `billingAccount.product.name` | string |  |
| `billingAccount.status` | object |  |
| `billingAccount.stripePlanId` | object |  |
| `createdAt` | string |  |
| `domain` | string |  |
| `host` | object |  |
| `id` | number |  |
| `name` | string |  |
| `owner.createdAt` | string |  |
| `owner.id` | number |  |
| `owner.name` | string |  |
| `owner.picture` | object |  |
| `owner.ref` | string |  |
| `owner.type` | string |  |
| `updatedAt` | string |  |
| `userOrgPrefs.showGristTour` | boolean |  |

## Native endpoint

Through the native Grist API, this operation is `GET /orgs/:orgId` (base URL `https://docs.getgrist.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization.md) for the provider-specific parameters and requirements.

