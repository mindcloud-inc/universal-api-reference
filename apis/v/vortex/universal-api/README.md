# <img src="https://images.mindcloud.co/apps/icons/apple-touch-icon-2_1775063193806.png" alt="Vortex logo" width="28" height="28"> Vortex: Universal API

Manage invitations and autojoin domain configuration in Vortex.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vortex/latest
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.vortexsoftware.com
- **Vendor API docs:** https://docs.vortexsoftware.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Autojoin Domain By Id](actions/get-autojoin-domain-by-id.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vortex/actions/get-autojoin-domain-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Accept Invitation](actions/accept-invitation.md) | update |  |
| [Configure Autojoin Domains](actions/configure-autojoin-domains.md) | create |  |
| [Create Invitation](actions/create-invitation.md) | create |  |
| [Delete Autojoin Domain](actions/delete-autojoin-domain.md) | delete |  |
| [Delete Invitation](actions/delete-invitation.md) | delete |  |
| [Delete Invitations By Group](actions/delete-invitations-by-group.md) | delete |  |
| [Delete Invitations By Scope](actions/delete-invitations-by-scope.md) | delete |  |
| [Get Autojoin Domain By Id](actions/get-autojoin-domain-by-id.md) | read |  |
| [Get Autojoin Domains By Scope](actions/get-autojoin-domains-by-scope.md) | read |  |
| [Get Autojoin Invitations By Domain](actions/get-autojoin-invitations-by-domain.md) | read |  |
| [Get Invitation](actions/get-invitation.md) | read |  |
| [List Open Invitations By Group](actions/list-open-invitations-by-group.md) | read |  |
| [List Open Invitations By Scope](actions/list-open-invitations-by-scope.md) | read |  |
| [List Open Invitations For Invitee](actions/list-open-invitations-for-invitee.md) | read |  |
| [Reinvite Invitation](actions/reinvite-invitation.md) | update |  |
| [Sync Internal Invitation Decision](actions/sync-internal-invitation-decision.md) | update |  |

