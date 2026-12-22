# Microsoft Entra: List Organizations



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftEntra/actions/list-organizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Entra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftEntra/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftEntra/actions/list-organizations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `select` | string | no | Comma-separated organization properties to return. Example: `id,displayName,verifiedDomains`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignedPlans": [
        {
          "assignedDateTime": "2026-05-07T12:00:00.000Z",
          "capabilityStatus": "string",
          "service": "string",
          "servicePlanId": "string"
        }
      ],
      "businessPhones": [
        "string"
      ],
      "city": "string",
      "country": "string",
      "countryLetterCode": "string",
      "createdDateTime": "2026-05-07T12:00:00.000Z",
      "defaultUsageLocation": "string",
      "deletedDateTime": "2026-05-07T12:00:00.000Z",
      "directorySizeQuota": {
        "total": 1,
        "used": 1
      },
      "displayName": "Ava Chen",
      "id": "string",
      "isMultipleDataLocationsForServicesEnabled": true,
      "onPremisesLastSyncDateTime": "2026-05-07T12:00:00.000Z",
      "onPremisesSyncEnabled": true,
      "partnerTenantType": "string",
      "postalCode": "string",
      "preferredLanguage": "string",
      "privacyProfile": {},
      "provisionedPlans": [
        {
          "capabilityStatus": "string",
          "provisioningStatus": "string",
          "service": "string"
        }
      ],
      "state": "string",
      "street": "string",
      "technicalNotificationMails": [
        "ava@example.com"
      ],
      "tenantType": "string",
      "verifiedDomains": [
        {
          "capabilities": "string",
          "isDefault": true,
          "isInitial": true,
          "name": "Ava Chen",
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignedPlans[].assignedDateTime` | date |  |
| `assignedPlans[].capabilityStatus` | string |  |
| `assignedPlans[].service` | string |  |
| `assignedPlans[].servicePlanId` | string |  |
| `businessPhones[]` | string |  |
| `city` | string |  |
| `country` | string |  |
| `countryLetterCode` | string |  |
| `createdDateTime` | date |  |
| `defaultUsageLocation` | string |  |
| `deletedDateTime` | date |  |
| `directorySizeQuota.total` | number |  |
| `directorySizeQuota.used` | number |  |
| `displayName` | string |  |
| `id` | string |  |
| `isMultipleDataLocationsForServicesEnabled` | boolean |  |
| `onPremisesLastSyncDateTime` | date |  |
| `onPremisesSyncEnabled` | boolean |  |
| `partnerTenantType` | string |  |
| `postalCode` | string |  |
| `preferredLanguage` | string |  |
| `privacyProfile` | object |  |
| `provisionedPlans[].capabilityStatus` | string |  |
| `provisionedPlans[].provisioningStatus` | string |  |
| `provisionedPlans[].service` | string |  |
| `state` | string |  |
| `street` | string |  |
| `technicalNotificationMails[]` | string |  |
| `tenantType` | string |  |
| `verifiedDomains[].capabilities` | string |  |
| `verifiedDomains[].isDefault` | boolean |  |
| `verifiedDomains[].isInitial` | boolean |  |
| `verifiedDomains[].name` | string |  |
| `verifiedDomains[].type` | string |  |

## Native endpoint

Through the native Microsoft Entra API, this operation is `GET /organization` (base URL `https://graph.microsoft.com/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organizations.md) for the provider-specific parameters and requirements.

