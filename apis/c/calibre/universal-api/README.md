# <img src="https://images.mindcloud.co/apps/icons/calibre_1774231388381.png" alt="Calibre logo" width="28" height="28"> Calibre: Universal API

Calibre helps teams monitor website performance, automate snapshots and deployments, and run performance tests across sites and preview environments.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/calibre/latest
- **Category:** IT Operations / Observability
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://calibreapp.com/
- **Vendor API docs:** https://calibreapp.com/docs/automation/node

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sites](actions/list-sites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calibre/actions/list-sites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Deploy

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deploy](actions/create-deploy.md) | create | Creates a new deploy in Calibre. |
| [Delete Deploy](actions/delete-deploy.md) | delete | Deletes an existing deploy from Calibre. |
| [List Deploys](actions/list-deploys.md) | read | Retrieves deploys for a site from Calibre. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Create Integration](actions/create-integration.md) | create | Creates a new integration in Calibre. |
| [List Integrations](actions/list-integrations.md) | read | Retrieves integrations for a site from Calibre. |
| [Update Integration](actions/update-integration.md) | update | Updates an existing integration in Calibre. |

### Metric

| Action | Operation | Description |
| --- | --- | --- |
| [List Site Metrics](actions/list-site-metrics.md) | read | Retrieves timeseries metrics for a site from Calibre. |

### Page Test

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page Test](actions/create-page-test.md) | create | Creates a new page test in Calibre. |
| [Download Test Artifacts](actions/download-test-artifacts.md) | read | Retrieves artifact download URLs for a page test from Calibre. |
| [Get Page Test](actions/get-page-test.md) | read | Retrieves a page test by UUID from Calibre. |
| [List Page Tests](actions/list-page-tests.md) | read | Retrieves page tests for a site from Calibre. |

### Pull Request Review

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pull Request Review](actions/create-pull-request-review.md) | create | Creates a new pull request review in Calibre. |
| [Get Pull Request Review](actions/get-pull-request-review.md) | read | Retrieves a pull request review by branch from Calibre. |
| [List Pull Request Reviews](actions/list-pull-request-reviews.md) | read | Retrieves pull request reviews from Calibre. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site](actions/create-site.md) | create | Creates a new site in Calibre. |
| [List Sites](actions/list-sites.md) | read | Retrieves all available sites from Calibre. |

### Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Snapshot](actions/create-snapshot.md) | create | Creates a new snapshot for a site in Calibre. |
| [Delete Snapshot](actions/delete-snapshot.md) | delete | Deletes an existing snapshot from Calibre. |
| [Download Snapshot Artifacts](actions/download-snapshot-artifacts.md) | read | Retrieves artifact download URLs for a snapshot from Calibre. |
| [Get Snapshot Metrics](actions/get-snapshot-metrics.md) | read | Retrieves metrics for a single snapshot from Calibre. |
| [List Snapshots](actions/list-snapshots.md) | read | Retrieves snapshots for a site from Calibre. |

### Testprofile

| Action | Operation | Description |
| --- | --- | --- |
| [Create Test Profile](actions/create-test-profile.md) | create | Creates a new test profile in Calibre. |
| [List Test Profiles](actions/list-test-profiles.md) | read | Retrieves test profiles for a site from Calibre. |
| [Update Test Profile](actions/update-test-profile.md) | update | Updates an existing test profile in Calibre. |

