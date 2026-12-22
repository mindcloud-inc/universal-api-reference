# Fabric Universal API Examples

These examples use the MindCloud API key and Fabric connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Workspace



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fabric/actions/get-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fabric/actions/get-workspace/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "avatarStoragePath": "string",
      "avatarUrl": "https://example.com",
      "createdAt": "string",
      "deletedAt": "string",
      "description": "string",
      "id": "string",
      "isFreeTrialAvailable": true,
      "marketing": {},
      "membersCount": 1,
      "modifiedAt": "string",
      "parentWorkspaceId": "string",
      "planBilling": "string",
      "planHasDefaultPaymentMethod": true,
      "planModifiedAt": "string",
      "planStatus": "string",
      "planStoreId": "string",
      "planStoreType": "string",
      "planTier": "string",
      "referral": {},
      "referralCode": "string",
      "rewardfulReferral": "string",
      "slug": "string",
      "stripeCustomerId": "string",
      "title": "string",
      "trialEndingAt": "string",
      "type": "string",
      "userId": "string",
      "workspaceRoles": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get Workspace action reference](actions/get-workspace.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fabric/latest/actions/get-workspace).

## Confirm Workspace Deletion



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fabric/actions/confirm-workspace-deletion/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fabric/actions/confirm-workspace-deletion/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Confirm Workspace Deletion action reference](actions/confirm-workspace-deletion.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/fabric/latest/actions/confirm-workspace-deletion).
