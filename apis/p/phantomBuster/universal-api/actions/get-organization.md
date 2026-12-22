# PhantomBuster: Get Organization

Retrieves organization details from PhantomBuster.

```
POST https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PhantomBuster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/get-organization/run', {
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
| `withCrmIntegrations` | string | no |  |
| `withCustomPrompts` | string | no |  |
| `withGlobalObject` | string | no |  |
| `withProxies` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billingFirstName": "Ava",
      "billingLastName": "Chen",
      "billingMail": "string",
      "company": "string",
      "createdAt": 1,
      "dailyAiCredit": 1,
      "dailyCaptcha": 1,
      "dailyDiscoveredMail": 1,
      "dailyExecutionTime": 1,
      "dailyMail": 1,
      "displayName": "Ava Chen",
      "id": "string",
      "isV3": true,
      "name": "Ava Chen",
      "plan": {
        "agents": 1,
        "isAvailable": true,
        "name": "Ava Chen",
        "parallelism": 1,
        "scripts": 1
      },
      "planSlug": "string",
      "planStartedAt": 1,
      "s3Folder": "string",
      "s3Storage": 1,
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingFirstName` | string |  |
| `billingLastName` | string |  |
| `billingMail` | string |  |
| `company` | string |  |
| `createdAt` | number |  |
| `dailyAiCredit` | number |  |
| `dailyCaptcha` | number |  |
| `dailyDiscoveredMail` | number |  |
| `dailyExecutionTime` | number |  |
| `dailyMail` | number |  |
| `displayName` | string |  |
| `id` | string |  |
| `isV3` | boolean |  |
| `name` | string |  |
| `plan.agents` | number |  |
| `plan.isAvailable` | boolean |  |
| `plan.name` | string |  |
| `plan.parallelism` | number |  |
| `plan.scripts` | number |  |
| `planSlug` | string |  |
| `planStartedAt` | number |  |
| `s3Folder` | string |  |
| `s3Storage` | number |  |
| `timezone` | string |  |

## Native endpoint

Through the native PhantomBuster API, this operation is `GET /orgs/fetch` (base URL `https://api.phantombuster.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization.md) for the provider-specific parameters and requirements.

