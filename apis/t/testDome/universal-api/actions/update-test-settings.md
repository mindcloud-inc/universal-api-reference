# TestDome: Update Test Settings

Updates test settings in TestDome.

```
POST https://connect.mindcloud.co/v2/universal/apps/testDome/actions/update-test-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TestDome `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testDome/actions/update-test-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "showFinalScoreToCandidate": true,
    "testId": 1,
    "timingPolicy": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testDome/actions/update-test-settings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "showFinalScoreToCandidate": true,
      "testId": 1,
      "timingPolicy": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `databaseOptions` | list<string> | no |  |
| `description` | string | no |  |
| `integrationDeadlineInDays` | number | no |  |
| `integrationProctoring` | boolean | no |  |
| `isAiForbidden` | boolean | no |  |
| `name` | string | yes |  |
| `notifyTo` | list<string> | no |  |
| `showFinalScoreToCandidate` | boolean | yes |  |
| `testId` | number | yes |  |
| `timingPolicy` | string | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native TestDome API returns.

## Native endpoint

Through the native TestDome API, this operation is `PATCH /tests/:testId/settings` (base URL `https://api.staging.testdome.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-test-settings.md) for the provider-specific parameters and requirements.

