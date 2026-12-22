# <img src="https://images.mindcloud.co/apps/icons/68fa36b84dda3ca442eb609c-n-fg7jw3r-bo4v-mim-wu1d-nsgy-ozu-jgzja5m-qich-ccvm-a_1781897956896.png" alt="HeadshotPro logo" width="28" height="28"> HeadshotPro: Universal API

HeadshotPro lets organizations manage team invites, teams, team members, models, headshots, favorites, and whitelabel onboarding through the HeadshotPro organization API. This draft is built from the public API docs at https://www.headshotpro.com/api and validated against a live tenant API key.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/headshotPro/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.headshotpro.com
- **Vendor API docs:** https://www.headshotpro.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Organization](actions/get-organization.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/headshotPro/actions/get-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Invite

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invite](actions/create-invite.md) | create | Creates a new invite in HeadshotPro. |
| [Get Invite By Email](actions/get-invite-by-email.md) | read | Finds an invite in HeadshotPro by email address. |
| [List Invites](actions/list-invites.md) | read | Retrieves invites from HeadshotPro. |
| [Revoke Invite](actions/revoke-invite.md) | delete | Revokes an invite in HeadshotPro by email address. |

### Model

| Action | Operation | Description |
| --- | --- | --- |
| [Create Model](actions/create-model.md) | create | Creates a new model in HeadshotPro. |
| [Delete Model](actions/delete-model.md) | delete | Deletes an existing model from HeadshotPro. |
| [Get Model](actions/get-model.md) | read | Retrieves a model from HeadshotPro. |
| [List Models](actions/list-models.md) | read | Retrieves models from HeadshotPro. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits](actions/get-credits.md) | read | Retrieves available credits from HeadshotPro. |
| [Get Organization](actions/get-organization.md) | read | Retrieves organization details from HeadshotPro. |

### Photo

| Action | Operation | Description |
| --- | --- | --- |
| [Get Favorite Model Photo](actions/get-favorite-model-photo.md) | read | Retrieves a model's favorite photo from HeadshotPro. |
| [Get Model Photo](actions/get-model-photo.md) | read | Retrieves a model photo from HeadshotPro. |
| [List Favorite Photos](actions/list-favorite-photos.md) | read | Retrieves favorite photos from HeadshotPro. |
| [List Model Photos](actions/list-model-photos.md) | read | Retrieves photos for a model in HeadshotPro. |

### Photo Download

| Action | Operation | Description |
| --- | --- | --- |
| [Download Model Photos](actions/download-model-photos.md) | read | Retrieves download URLs for model photos from HeadshotPro. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create | Creates a new team in HeadshotPro. |
| [Delete Team](actions/delete-team.md) | delete | Deletes an existing team from HeadshotPro. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from HeadshotPro. |
| [Update Team](actions/update-team.md) | update | Updates an existing team in HeadshotPro. |

### Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [Add Members To Team](actions/add-members-to-team.md) | update | Adds members to a team in HeadshotPro. |
| [List Accepted Team Members](actions/list-accepted-team-members.md) | read | Retrieves accepted team members from HeadshotPro. |
| [List Finished Team Members](actions/list-finished-team-members.md) | read | Retrieves finished team members from HeadshotPro. |
| [List Pending Team Members](actions/list-pending-team-members.md) | read | Retrieves pending team members from HeadshotPro. |
| [List Team Members](actions/list-team-members.md) | read | Retrieves team members from HeadshotPro. |

