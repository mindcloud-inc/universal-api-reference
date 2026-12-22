# <img src="https://images.mindcloud.co/apps/icons/images-1_1774550770260.png" alt="Socket logo" width="28" height="28"> Socket: Universal API

Socket: Manage dependencies, scans, alerts, policies, and repositories

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/socket/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 91
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://socket.dev
- **Vendor API docs:** https://docs.socket.dev/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Quota](actions/get-quota.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socket/actions/get-quota/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (91)

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [List Alerts](actions/list-alerts.md) | read | Retrieves latest organization alerts from Socket. |

### Alert Triage

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Alert Triage](actions/delete-alert-triage.md) | delete | Deletes an existing alert triage rule from Socket. |
| [List Alert Triage](actions/list-alert-triage.md) | read | Retrieves organization alert triage rules from Socket. |
| [Update Alert Triage](actions/update-alert-triage.md) | update | Creates or updates alert triage rules in Socket. |

### Alert Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alert Types Metadata](actions/get-alert-types-metadata.md) | create | Retrieves alert type metadata from Socket. |

### Api Token

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Token](actions/create-api-token.md) | create | Creates a new API token in Socket. |
| [List API Tokens](actions/list-api-tokens.md) | read | Retrieves organization API tokens from Socket. |
| [Revoke API Token](actions/revoke-api-token.md) | delete | Revokes an existing API token in Socket. |
| [Rotate API Token](actions/rotate-api-token.md) | update | Rotates an existing API token in Socket. |
| [Update API Token](actions/update-api-token.md) | update | Updates an existing API token in Socket. |

### Audit Log Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Audit Log Events](actions/get-audit-log-events.md) | read | Retrieves audit log events from Socket. |

### Dependency

| Action | Operation | Description |
| --- | --- | --- |
| [Search Dependencies](actions/search-dependencies.md) | read | Finds dependencies used in Socket by search criteria. |

### Dependency Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Dependencies Snapshot](actions/create-dependencies-snapshot.md) | create | Creates a dependency snapshot in Socket. |

### Diff Scan

| Action | Operation | Description |
| --- | --- | --- |
| [Create Diff Scan from IDs](actions/create-diff-scan-from-ids.md) | create | Creates a diff scan in Socket from scan IDs. |
| [Create Diff Scan from Repository](actions/create-diff-scan-from-repository.md) | create | Creates a diff scan in Socket from a repository. |
| [Delete Diff Scan](actions/delete-diff-scan.md) | delete | Deletes an existing diff scan from Socket. |
| [Get Diff Scan](actions/get-diff-scan.md) | read | Retrieves a diff scan from Socket. |
| [Get Diff Scan GFM](actions/get-diff-scan-gfm.md) | read | Retrieves a diff scan as GitHub Flavored Markdown from Socket. |
| [List Diff Scans](actions/list-diff-scans.md) | read | Retrieves organization diff scans from Socket. |

### Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export CycloneDX SBOM](actions/export-cyclonedx-sbom.md) | read | Exports a Socket SBOM in CycloneDX format. |
| [Export OpenVEX](actions/export-openvex.md) | read | Exports OpenVEX vulnerability data from Socket. |
| [Export SPDX SBOM](actions/export-spdx-sbom.md) | read | Exports a Socket SBOM in SPDX format. |

### Fix

| Action | Operation | Description |
| --- | --- | --- |
| [Fetch Fixes](actions/fetch-fixes.md) | read | Retrieves available vulnerability fixes from Socket. |

### Full Scan

| Action | Operation | Description |
| --- | --- | --- |
| [Create Full Scan](actions/create-full-scan.md) | create | Creates a new full scan in Socket. |
| [Create Full Scan from Archive](actions/create-full-scan-from-archive.md) | create | Creates a full scan in Socket from an archive. |
| [Delete Full Scan](actions/delete-full-scan.md) | delete | Deletes an existing full scan from Socket. |
| [Download Full Scan Files Tar](actions/download-full-scan-files-tar.md) | read | Downloads a full scan tarball from Socket. |
| [Export Full Scan CSV](actions/export-full-scan-csv.md) | read | Exports full scan alerts from Socket as CSV. |
| [Export Full Scan PDF](actions/export-full-scan-pdf.md) | read | Exports full scan alerts from Socket as PDF. |
| [Get Full Scan Diff](actions/get-full-scan-diff.md) | read | Retrieves a full scan diff from Socket. |
| [Get Full Scan Diff GFM](actions/get-full-scan-diff-gfm.md) | read | Retrieves a full scan diff as GitHub Flavored Markdown from Socket. |
| [Get Full Scan Metadata](actions/get-full-scan-metadata.md) | read | Retrieves full scan metadata from Socket. |
| [List Alert Full Scans](actions/list-alert-full-scans.md) | read | Retrieves full scans associated with alerts from Socket. |
| [List Full Scans](actions/list-full-scans.md) | read | Retrieves organization full scans from Socket. |
| [Rescan Full Scan](actions/rescan-full-scan.md) | update | Rescans an existing full scan in Socket. |
| [Stream Full Scan](actions/stream-full-scan.md) | read | Streams full scan artifacts from Socket. |

### Historical Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trend of Historical Alerts](actions/get-trend-of-historical-alerts.md) | read | Retrieves historical alert trends from Socket. |
| [List Historical Alerts](actions/list-historical-alerts.md) | read | Retrieves historical organization alerts from Socket. |

### Historical Dependency

| Action | Operation | Description |
| --- | --- | --- |
| [Get Trend of Historical Dependencies](actions/get-trend-of-historical-dependencies.md) | read | Retrieves historical dependency trends from Socket. |

### Historical Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [List Historical Snapshots](actions/list-historical-snapshots.md) | read | Retrieves historical organization snapshots from Socket. |
| [Start Historical Data Snapshot Job](actions/start-historical-data-snapshot-job.md) | create | Starts a historical data snapshot job in Socket. |

### Integration Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integration Events](actions/get-integration-events.md) | read | Retrieves organization integration events from Socket. |

### License Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get License Metadata](actions/get-license-metadata.md) | create | Retrieves license metadata records from Socket. |

### License Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Compare License Data with Policy](actions/compare-license-data-with-policy.md) | update | Compares package license data with a Socket policy. |
| [Get License Policy](actions/get-license-policy.md) | read | Retrieves an organization license policy from Socket. |
| [Get Organization License Policy](actions/get-organization-license-policy.md) | read | Retrieves a deprecated organization license policy from Socket. |
| [Saturate License Policy](actions/saturate-license-policy.md) | update | Retrieves a saturated Socket license policy. |
| [Update License Policy](actions/update-license-policy.md) | update | Updates an organization license policy in Socket. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Retrieves organizations associated with your Socket token. |

### Organization Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Analytics](actions/get-organization-analytics.md) | read | Retrieves organization analytics data from Socket. |

### Package

| Action | Operation | Description |
| --- | --- | --- |
| [Get Packages by PURL](actions/get-packages-by-purl.md) | read | Retrieves packages by PURL from Socket. |
| [Get Packages by PURL for Organization](actions/get-packages-by-purl-for-organization.md) | read | Retrieves packages by PURL for a Socket organization. |

### Package Issue

| Action | Operation | Description |
| --- | --- | --- |
| [Get Issues by Package](actions/get-issues-by-package.md) | read | Retrieves package issue details from Socket. |

### Package Score

| Action | Operation | Description |
| --- | --- | --- |
| [Get Score by Package](actions/get-score-by-package.md) | read | Retrieves a package score from Socket. |

### Quota

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quota](actions/get-quota.md) | read | Retrieves current API quota details from Socket. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Report](actions/delete-report.md) | delete | Deletes an existing report from Socket. |
| [Get Report Supported Files](actions/get-report-supported-files.md) | read | Retrieves supported report files from Socket. |
| [List Reports](actions/list-reports.md) | read | Retrieves uploaded analysis reports from Socket. |
| [Upload Report](actions/upload-report.md) | create | Uploads an analysis report to Socket. |
| [View Report](actions/view-report.md) | read | Retrieves an uploaded report from Socket. |

### Repository

| Action | Operation | Description |
| --- | --- | --- |
| [Create Repository](actions/create-repository.md) | create | Creates a new repository in Socket. |
| [Delete Repository](actions/delete-repository.md) | delete | Deletes an existing repository from Socket. |
| [Get Repository](actions/get-repository.md) | read | Retrieves detailed repository data from Socket. |
| [List GitHub Repositories](actions/list-git-hub-repositories.md) | read | Retrieves GitHub repositories available in Socket. |
| [List Repositories](actions/list-repositories.md) | read | Retrieves organization repositories available in Socket. |
| [Update Repository](actions/update-repository.md) | update | Updates an existing repository in Socket. |

### Repository Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Repository Analytics](actions/get-repository-analytics.md) | read | Retrieves repository analytics data from Socket. |

### Repository Label

| Action | Operation | Description |
| --- | --- | --- |
| [Associate Repository Label](actions/associate-repository-label.md) | update | Associates a repository label with a Socket repository. |
| [Create Repository Label](actions/create-repository-label.md) | create | Creates a new repository label in Socket. |
| [Delete Repository Label](actions/delete-repository-label.md) | delete | Deletes an existing repository label from Socket. |
| [Disassociate Repository Label](actions/disassociate-repository-label.md) | update | Disassociates a repository label from a Socket repository. |
| [Get Repository Label](actions/get-repository-label.md) | read | Retrieves a repository label from Socket. |
| [List Repository Labels](actions/list-repository-labels.md) | read | Retrieves repository labels configured in Socket. |
| [Update Repository Label](actions/update-repository-label.md) | update | Updates an existing repository label in Socket. |

### Repository Label Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Repository Label Setting](actions/delete-repository-label-setting.md) | delete | Deletes an existing repository label setting from Socket. |
| [Get Repository Label Setting](actions/get-repository-label-setting.md) | read | Retrieves a repository label setting from Socket. |
| [Update Repository Label Setting](actions/update-repository-label-setting.md) | update | Updates an existing repository label setting in Socket. |

### Security Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Get Security Policy](actions/get-security-policy.md) | read | Retrieves an organization security policy from Socket. |
| [Update Security Policy](actions/update-security-policy.md) | update | Updates an organization security policy in Socket. |

### Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Settings](actions/calculate-settings.md) | create | Retrieves current settings for requested Socket organizations. |

### Socket Basics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Socket Basics Config](actions/get-socket-basics-config.md) | read | Retrieves Socket Basics configuration from Socket. |

### Supported Files

| Action | Operation | Description |
| --- | --- | --- |
| [Get Supported Files](actions/get-supported-files.md) | read | Retrieves supported full scan files from Socket. |

### Telemetry Config

| Action | Operation | Description |
| --- | --- | --- |
| [Get Telemetry Config](actions/get-telemetry-config.md) | read | Retrieves an organization telemetry configuration from Socket. |
| [Update Telemetry Config](actions/update-telemetry-config.md) | update | Updates an organization telemetry configuration in Socket. |

### Threat Feed

| Action | Operation | Description |
| --- | --- | --- |
| [Get Threat Feed Items](actions/get-threat-feed-items.md) | read | Retrieves deprecated threat feed items from Socket. |
| [Get Threat Feed Items for Organization](actions/get-threat-feed-items-for-organization.md) | read | Retrieves organization threat feed items from Socket. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Socket. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Socket. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a configured webhook from Socket. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves configured organization webhooks from Socket. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Socket. |

