# CodeQR - Link and QR Analytics: Get Project

Retrieves a project from CodeQR.

```
POST https://connect.mindcloud.co/v2/universal/apps/codeQRLinkAndQRAnalytics/actions/get-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CodeQR - Link and QR Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeQRLinkAndQRAnalytics/actions/get-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectSlug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeQRLinkAndQRAnalytics/actions/get-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectSlug": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectSlug` | string | yes | The slug for the project to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clicks": 1,
      "conversionEnabled": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "domains": [
        {}
      ],
      "domainsLimit": 1,
      "id": "string",
      "linksUsage": 1,
      "metadata": {},
      "name": "Ava Chen",
      "plan": "string",
      "qrCodesUsage": 1,
      "scans": 1,
      "slug": "string",
      "tagsLimit": 1,
      "trialEndDate": "2026-05-07T12:00:00.000Z",
      "trialStartDate": "2026-05-07T12:00:00.000Z",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "users": [
        {}
      ],
      "usersLimit": 1,
      "webhookEnabled": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clicks` | number |  |
| `conversionEnabled` | boolean |  |
| `createdAt` | date |  |
| `domains` | array<object> |  |
| `domainsLimit` | number |  |
| `id` | string |  |
| `linksUsage` | number |  |
| `metadata` | object |  |
| `name` | string |  |
| `plan` | string |  |
| `qrCodesUsage` | number |  |
| `scans` | number |  |
| `slug` | string |  |
| `tagsLimit` | number |  |
| `trialEndDate` | date |  |
| `trialStartDate` | date |  |
| `updatedAt` | date |  |
| `users` | array<object> |  |
| `usersLimit` | number |  |
| `webhookEnabled` | boolean |  |

## Native endpoint

Through the native CodeQR - Link and QR Analytics API, this operation is `GET /projects/:projectSlug` (base URL `https://api.codeqr.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project.md) for the provider-specific parameters and requirements.

