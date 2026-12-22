# <img src="https://images.mindcloud.co/apps/icons/netlify_1772806449297.png" alt="Netlify logo" width="28" height="28"> Netlify: Universal API

Build websites, deploy apps, preview changes, and manage serverless functions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/netlify/latest
- **Category:** IT Operations / DevOps
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.netlify.com/
- **Vendor API docs:** https://open-api.netlify.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sites](actions/list-sites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netlify/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (30)

### Build

| Action | Operation | Description |
| --- | --- | --- |
| [Get Site Build](actions/get-site-build.md) | read |  |
| [List Site Builds](actions/list-site-builds.md) | read |  |

### Build Hook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site Build Hook](actions/create-site-build-hook.md) | create |  |
| [Delete Site Build Hook](actions/delete-site-build-hook.md) | delete |  |
| [List Site Build Hooks](actions/list-site-build-hooks.md) | read |  |
| [Update Site Build Hook](actions/update-site-build-hook.md) | update |  |

### Deploy

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Site Deploy](actions/cancel-site-deploy.md) | update |  |
| [Create Site Deploy](actions/create-site-deploy.md) | create |  |
| [Get Site Deploy](actions/get-site-deploy.md) | read |  |
| [List Site Deploys](actions/list-site-deploys.md) | read |  |
| [Restore Site Deploy](actions/restore-site-deploy.md) | update |  |
| [Rollback Site Deploy](actions/rollback-site-deploy.md) | update |  |

### Dns Zone

| Action | Operation | Description |
| --- | --- | --- |
| [Configure DNS for Site](actions/configure-dns-for-site.md) | update |  |
| [Get DNS for Site](actions/get-dns-for-site.md) | read |  |

### Environment Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Create Environment Variables](actions/create-environment-variables.md) | create |  |
| [Delete Environment Variable](actions/delete-environment-variable.md) | delete |  |
| [Get Environment Variable](actions/get-environment-variable.md) | read |  |
| [List Environment Variables](actions/list-environment-variables.md) | read |  |
| [Update Environment Variable](actions/update-environment-variable.md) | update |  |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [List Site Forms](actions/list-site-forms.md) | read |  |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site](actions/create-site.md) | create |  |
| [Delete Site](actions/delete-site.md) | delete |  |
| [Disable Site](actions/disable-site.md) | update |  |
| [Enable Site](actions/enable-site.md) | update |  |
| [Get Site](actions/get-site.md) | read |  |
| [List Sites](actions/list-sites.md) | read |  |
| [Update Site](actions/update-site.md) | update |  |

### Site Function

| Action | Operation | Description |
| --- | --- | --- |
| [Search Site Functions](actions/search-site-functions.md) | read |  |

### Submission

| Action | Operation | Description |
| --- | --- | --- |
| [List Form Submissions](actions/list-form-submissions.md) | read |  |
| [List Site Submissions](actions/list-site-submissions.md) | read |  |

