# <img src="https://images.mindcloud.co/apps/icons/ninetailed_1777044564151.png" alt="Ninetailed logo" width="28" height="28"> Ninetailed: Universal API

Manage audiences, experiments, and personalized experiences in Contentful

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ninetailed/latest
- **Category:** Marketing
- **Actions:** 41
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.contentful.com/products/personalization/
- **Vendor API docs:** https://www.contentful.com/developers/docs/personalization/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organization Spaces](actions/list-organization-spaces.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ninetailed/actions/list-organization-spaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "string"
  }
}'
```

## Actions (41)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Asset](actions/archive-asset.md) | update |  |
| [Create Asset](actions/create-asset.md) | create |  |
| [Create Or Update Asset By ID](actions/create-or-update-asset-by-id.md) | create |  |
| [Get Asset](actions/get-asset.md) | read |  |
| [List Assets](actions/list-assets.md) | read |  |
| [Process Asset](actions/process-asset.md) | update |  |
| [Publish Asset](actions/publish-asset.md) | update |  |
| [Unpublish Asset](actions/unpublish-asset.md) | update |  |

### Content Type

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Content Type](actions/activate-content-type.md) | update |  |
| [Create Or Update Content Type](actions/create-or-update-content-type.md) | update |  |
| [Get Content Type](actions/get-content-type.md) | read |  |
| [List Content Types](actions/list-content-types.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Entry](actions/archive-entry.md) | update |  |
| [Delete Entry](actions/delete-entry.md) | delete |  |
| [Patch Entry](actions/patch-entry.md) | update |  |
| [Publish Entry](actions/publish-entry.md) | update |  |
| [Unarchive Entry](actions/unarchive-entry.md) | update |  |
| [Unpublish Entry](actions/unpublish-entry.md) | update |  |

### Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Create Entry](actions/create-entry.md) | create |  |
| [Create Or Update Entry By ID](actions/create-or-update-entry-by-id.md) | update |  |
| [Get Entry](actions/get-entry.md) | read |  |
| [List Entries](actions/list-entries.md) | read |  |
| [List Published Entries](actions/list-published-entries.md) | read |  |

### Environments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Environment](actions/create-environment.md) | create |  |
| [Delete Environment](actions/delete-environment.md) | delete |  |
| [Get Environment](actions/get-environment.md) | read |  |
| [List Environments](actions/list-environments.md) | read |  |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read |  |
| [List Organizations](actions/list-organizations.md) | read |  |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Evaluate Profile](actions/evaluate-profile.md) | read |  |

### Roles

| Action | Operation | Description |
| --- | --- | --- |
| [List Roles](actions/list-roles.md) | read |  |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Spaces](actions/list-organization-spaces.md) | read |  |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Tag](actions/create-or-update-tag.md) | create |  |
| [List Tags](actions/list-tags.md) | read |  |

### Timezone Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Create Locale](actions/create-locale.md) | create |  |
| [List Locales](actions/list-locales.md) | read |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Content Type](actions/delete-content-type.md) | delete |  |
| [Update Locale](actions/update-locale.md) | update |  |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Webhook](actions/create-or-update-webhook.md) | create |  |
| [List Webhooks](actions/list-webhooks.md) | read |  |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get Space](actions/get-space.md) | read |  |

