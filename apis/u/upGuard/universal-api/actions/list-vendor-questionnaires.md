# UpGuard: List Vendor Questionnaires

Retrieves vendor questionnaires from your UpGuard account.

```
POST https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-vendor-questionnaires/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a UpGuard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-vendor-questionnaires/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/list-vendor-questionnaires/run', {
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
| `excludeArchived` | string | no | Exclude archived questionnaires from the results. |
| `usageType` | string | no | The usage type of questionnaires to return. |
| `vendorId` | string | no | The ID of the vendor whose questionnaires should be listed. |
| `vendorPrimaryHostname` | string | no | The primary hostname of the vendor whose questionnaires should be listed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "sharedQuestionnaires": [
        {
          "id": 1,
          "includedInRiskProfile": true,
          "inRemediation": true,
          "name": "Ava Chen",
          "publishedAt": "string"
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
| `sharedQuestionnaires[].id` | number |  |
| `sharedQuestionnaires[].includedInRiskProfile` | boolean |  |
| `sharedQuestionnaires[].inRemediation` | boolean |  |
| `sharedQuestionnaires[].name` | string |  |
| `sharedQuestionnaires[].publishedAt` | string |  |

## Native endpoint

Through the native UpGuard API, this operation is `GET /vendor/questionnaires/v2` (base URL `https://cyber-risk.upguard.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-vendor-questionnaires.md) for the provider-specific parameters and requirements.

