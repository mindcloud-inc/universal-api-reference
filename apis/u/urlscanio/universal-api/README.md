# <img src="https://images.mindcloud.co/apps/icons/urlscan-icon_1775854573946.png" alt="urlscan.io logo" width="28" height="28"> urlscan.io: Universal API

urlscan.io provides APIs for submitting website scans, retrieving scan results, searching historical scans, and managing saved searches, subscriptions, channels, incidents, and other security observables.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/urlscanio/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 50
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://urlscan.io
- **Vendor API docs:** https://docs.urlscan.io/guides/quickstart

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Quotas](actions/get-quotas.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/urlscanio/actions/get-quotas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (50)

### Brand

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Brands](actions/list-available-brands.md) | read |  |

### Brand Summary

| Action | Operation | Description |
| --- | --- | --- |
| [List Brand Summary](actions/list-brand-summary.md) | read |  |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Channel](actions/create-channel.md) | create |  |
| [Get Channel](actions/get-channel.md) | read |  |
| [List Channels](actions/list-channels.md) | read |  |
| [Update Channel](actions/update-channel.md) | update |  |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Countries](actions/list-available-countries.md) | read | Retrieves available scan countries from urlscan.io. |

### Data Dump File

| Action | Operation | Description |
| --- | --- | --- |
| [List Data Dump Files](actions/list-data-dump-files.md) | read |  |

### Data Dump Link

| Action | Operation | Description |
| --- | --- | --- |
| [Get Data Dump Link](actions/get-data-dump-link.md) | read |  |

### Dom Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [Get DOM Snapshot](actions/get-dom-snapshot.md) | read | Retrieves a scan DOM snapshot from urlscan.io. |

### File Download

| Action | Operation | Description |
| --- | --- | --- |
| [Download File](actions/download-file.md) | read | Retrieves a file from urlscan.io by file hash. |

### Hostname History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Hostname History](actions/get-hostname-history.md) | read |  |

### Incident

| Action | Operation | Description |
| --- | --- | --- |
| [Close Incident](actions/close-incident.md) | update | Updates an incident by closing it in urlscan.io. |
| [Copy Incident](actions/copy-incident.md) | create | Creates a copy of an incident in urlscan.io. |
| [Create Incident](actions/create-incident.md) | create | Creates a new incident in urlscan.io. |
| [Fork Incident](actions/fork-incident.md) | create | Creates a fork of an incident in urlscan.io. |
| [Get Incident](actions/get-incident.md) | read | Retrieves an existing incident from urlscan.io. |
| [Restart Incident](actions/restart-incident.md) | update | Updates an incident by restarting it in urlscan.io. |
| [Update Incident](actions/update-incident.md) | update | Updates an existing incident in urlscan.io. |

### Incident State

| Action | Operation | Description |
| --- | --- | --- |
| [Get Incident States](actions/get-incident-states.md) | read | Retrieves states for an incident in urlscan.io. |

### Live Scan

| Action | Operation | Description |
| --- | --- | --- |
| [Discard Live Scan](actions/discard-live-scan.md) | delete |  |
| [Run Live Scan](actions/run-live-scan.md) | create |  |
| [Store Live Scan](actions/store-live-scan.md) | update |  |

### Live Scan Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Live Scan Resource](actions/get-live-scan-resource.md) | read |  |

### Live Scan Task

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Live Scan Task](actions/submit-live-scan-task.md) | create |  |

### Live Scanner

| Action | Operation | Description |
| --- | --- | --- |
| [List Live Scanners](actions/list-live-scanners.md) | read |  |

### Malicious Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Get Malicious Lookup](actions/get-malicious-lookup.md) | read |  |

### Phishing Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Phishfeed Results](actions/get-phishfeed-results.md) | read |  |

### Quota

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quotas](actions/get-quotas.md) | read | Retrieves your current API quotas from urlscan.io. |

### Response

| Action | Operation | Description |
| --- | --- | --- |
| [Get Response Content](actions/get-response-content.md) | read |  |

### Saved Search

| Action | Operation | Description |
| --- | --- | --- |
| [Create Saved Search](actions/create-saved-search.md) | create |  |
| [Delete Saved Search](actions/delete-saved-search.md) | delete |  |
| [List Saved Searches](actions/list-saved-searches.md) | read |  |
| [Update Saved Search](actions/update-saved-search.md) | update |  |

### Saved Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Saved Search Results](actions/get-saved-search-results.md) | read |  |

### Scan

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Scan](actions/submit-scan.md) | create | Creates a new scan in urlscan.io. |

### Scan Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Scan Result](actions/get-scan-result.md) | read | Retrieves a scan result from urlscan.io. |

### Scan Visibility

| Action | Operation | Description |
| --- | --- | --- |
| [Reset Result Visibility](actions/reset-result-visibility.md) | delete | Deletes a scan result visibility override in urlscan.io. |
| [Update Result Visibility](actions/update-result-visibility.md) | update | Updates a scan result's visibility in urlscan.io. |

### Screenshot

| Action | Operation | Description |
| --- | --- | --- |
| [Get Screenshot](actions/get-screenshot.md) | read | Retrieves a scan screenshot from urlscan.io. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Historical Results](actions/search-historical-results.md) | read | Retrieves historical scan results from urlscan.io. |

### Similar Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Similar Results](actions/get-similar-results.md) | read |  |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create |  |
| [Delete Subscription](actions/delete-subscription.md) | delete |  |
| [List Subscriptions](actions/list-subscriptions.md) | read |  |
| [Update Subscription](actions/update-subscription.md) | update |  |

### Subscription Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscription Results](actions/get-subscription-results.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

### User Agent

| Action | Operation | Description |
| --- | --- | --- |
| [List User Agents](actions/list-user-agents.md) | read |  |

### Watchable Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [List Watchable Attributes](actions/list-watchable-attributes.md) | read | Retrieves watchable incident attributes from urlscan.io. |

