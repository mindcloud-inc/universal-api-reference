# Statsig: Update team

Updates a team in Statsig.

```
POST https://connect.mindcloud.co/v2/universal/apps/statsig/actions/update-team-patch-console-v1-users-teams-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statsig `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statsig/actions/update-team-patch-console-v1-users-teams-id/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statsig/actions/update-team-patch-console-v1-users-teams-id/run', {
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
| `id` | string | yes | id |
| `name` | string | no | Request body field. |
| `description` | string | no | Request body field. |
| `members` | list | no | Request body field. |
| `admins` | list | no | Request body field. |
| `defaultGateMetrics` | list | no | Request body field. |
| `defaultExperimentPrimaryMetrics` | list | no | Request body field. |
| `defaultExperimentSecondaryMetrics` | list | no | Request body field. |
| `defaultHoldoutMetrics` | list | no | Request body field. |
| `changeTeamConfigs` | string | no | Request body field. |
| `reviewApproval` | string | no | Request body field. |
| `defaultTargetApplications` | list | no | Request body field. |
| `defaultHoldoutID` | string | no | Request body field. |
| `requireReviews` | boolean | no | Request body field. |
| `requireGateTemplates` | boolean | no | Request body field. |
| `requireExperimentTemplates` | boolean | no | Request body field. |
| `requireDynamicConfigTemplates` | boolean | no | Request body field. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Statsig response data payload. |
| `message` | string | Statsig response message. |

## Native endpoint

Through the native Statsig API, this operation is `PATCH /console/v1/users/teams/{id}` (base URL `https://statsigapi.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-team-patch-console-v1-users-teams-id.md) for the provider-specific parameters and requirements.

