# <img src="https://images.mindcloud.co/apps/icons/quiltt_1775223973553.png" alt="Quiltt logo" width="28" height="28"> Quiltt: Universal API

Quiltt is a unified open banking API for profile management, connector orchestration, and financial data access across multiple providers.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/quiltt/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.quiltt.io
- **Vendor API docs:** https://www.quiltt.dev/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Profiles](actions/list-profiles.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quiltt/actions/list-profiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Create Straddle Processor Token](actions/create-straddle-processor-token.md) | create |  |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Check Session Token](actions/check-session-token.md) | read |  |
| [Issue Session Token](actions/issue-session-token.md) | create |  |
| [Issue Session Token For New Profile](actions/issue-session-token-for-new-profile.md) | create |  |
| [Revoke Session Token](actions/revoke-session-token.md) | delete |  |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook Subscription](actions/create-webhook-subscription.md) | create |  |

### User Profiles

| Action | Operation | Description |
| --- | --- | --- |
| [Create Profile](actions/create-profile.md) | create |  |
| [Delete Profile](actions/delete-profile.md) | delete |  |
| [Get Profile](actions/get-profile.md) | read |  |
| [List Profiles](actions/list-profiles.md) | read |  |
| [Update Profile](actions/update-profile.md) | update |  |

