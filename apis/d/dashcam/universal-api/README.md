# <img src="https://images.mindcloud.co/apps/icons/dashcam_1775240023112.png" alt="Dashcam logo" width="28" height="28"> Dashcam: Universal API

Dashcam helps teams manage TestDriver replays, projects, test runs, usage, and supporting team settings from TestDriver's Dashcam console.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dashcam/latest
- **Category:** IT Operations / DevOps
- **Actions:** 47
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://testdriver.ai
- **Vendor API docs:** https://docs.testdriver.ai

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Billing Usage](actions/get-billing-usage.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dashcam/actions/get-billing-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (47)

### Build

| Action | Operation | Description |
| --- | --- | --- |
| [Download Build](actions/download-build.md) | read | Downloads a build from Dashcam. |

### Cache

| Action | Operation | Description |
| --- | --- | --- |
| [Clear Cache](actions/clear-cache.md) | delete | Clears cache entries in Dashcam. |

### Cache Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Cache By Prompt](actions/delete-cache-by-prompt.md) | delete | Deletes cache entries by prompt in Dashcam. |
| [Delete Cache Entry](actions/delete-cache-entry.md) | delete | Deletes a cache entry from Dashcam. |
| [List Cache Entries](actions/list-cache-entries.md) | read | Retrieves cache entries from Dashcam. |

### Checkout Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Checkout Session](actions/create-checkout-session.md) | create | Creates a checkout session in Dashcam. |

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Comment](actions/create-comment.md) | create | Creates a comment in Dashcam. |
| [Delete Comment](actions/delete-comment.md) | delete | Deletes a comment from Dashcam. |
| [List Comments](actions/list-comments.md) | read | Retrieves comments from Dashcam. |

### Coverage Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Coverage Report](actions/get-coverage-report.md) | read | Retrieves a coverage report from Dashcam. |

### Interaction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cache Entry Interactions](actions/get-cache-entry-interactions.md) | read | Retrieves interactions for a cache entry from Dashcam. |
| [Get Replay Interactions](actions/get-replay-interactions.md) | read | Retrieves replay interactions from Dashcam. |
| [Get Test Case Interactions](actions/get-test-case-interactions.md) | read | Retrieves interactions for a test case from Dashcam. |

### Log File

| Action | Operation | Description |
| --- | --- | --- |
| [Download Log](actions/download-log.md) | read | Downloads a log file from Dashcam. |

### Pending Invite

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Pending Invite](actions/remove-pending-invite.md) | delete | Removes a pending invite from Dashcam. |

### Performance Report

| Action | Operation | Description |
| --- | --- | --- |
| [Download Replay Performance](actions/download-replay-performance.md) | read | Downloads a replay performance report from Dashcam. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a project in Dashcam. |
| [Delete Project](actions/delete-project.md) | delete | Deletes a project from Dashcam. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Dashcam. |
| [Update Project](actions/update-project.md) | update | Updates a project in Dashcam. |

### Replay

| Action | Operation | Description |
| --- | --- | --- |
| [Clone Replay](actions/clone-replay.md) | update | Clones a replay in Dashcam. |
| [Delete Replay](actions/delete-replay.md) | delete | Deletes a replay from Dashcam. |
| [Get Replay](actions/get-replay.md) | read | Retrieves a replay from Dashcam. |
| [List Replays](actions/list-replays.md) | read | Retrieves replays from Dashcam. |
| [Mark Replay Viewed](actions/mark-replay-viewed.md) | update | Marks a replay as viewed in Dashcam. |
| [Move Replay](actions/move-replay.md) | update | Moves a replay in Dashcam. |
| [Publish Replay](actions/publish-replay.md) | update | Publishes a replay in Dashcam. |
| [Save Replay Draft](actions/save-replay-draft.md) | update | Saves a replay draft in Dashcam. |

### Replay Access

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Replay Access](actions/delete-replay-access.md) | delete | Deletes replay access from Dashcam. |
| [Invite Replay Access](actions/invite-replay-access.md) | update | Invites a user to access a replay in Dashcam. |
| [Update Replay Access](actions/update-replay-access.md) | update | Updates replay access in Dashcam. |

### Replay Access Request

| Action | Operation | Description |
| --- | --- | --- |
| [Request Replay Access](actions/request-replay-access.md) | create | Requests access to a replay in Dashcam. |

### Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Billing Usage](actions/get-billing-usage.md) | read | Retrieves billing usage from Dashcam. |
| [Get Parallel Slots](actions/get-parallel-slots.md) | read | Retrieves parallel slot details from Dashcam. |
| [Get Public Stats](actions/get-public-stats.md) | read | Retrieves public stats from Dashcam. |
| [Get Testdriver Stats](actions/get-testdriver-stats.md) | read | Retrieves TestDriver stats from Dashcam. |
| [List Usage Records](actions/list-usage-records.md) | read | Retrieves usage records from Dashcam. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Get Portal Session](actions/get-portal-session.md) | read | Retrieves a billing portal session from Dashcam. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Get Team](actions/get-team.md) | read | Retrieves team details from Dashcam. |
| [Update Team Auto Join](actions/update-team-auto-join.md) | update | Updates team auto-join in Dashcam. |
| [Update Team Name](actions/update-team-name.md) | update | Updates a team name in Dashcam. |

### Team Invite

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Team Member](actions/invite-team-member.md) | create | Invites a team member in Dashcam. |

### Team Member

| Action | Operation | Description |
| --- | --- | --- |
| [Remove Team Member](actions/remove-team-member.md) | delete | Removes a team member from Dashcam. |

### Test Case

| Action | Operation | Description |
| --- | --- | --- |
| [Get Replay Test Cases](actions/get-replay-test-cases.md) | read | Retrieves test cases for a replay from Dashcam. |

### Test Result

| Action | Operation | Description |
| --- | --- | --- |
| [List Testdriver Results](actions/list-testdriver-results.md) | read | Retrieves TestDriver test results from Dashcam. |

### Test Suite

| Action | Operation | Description |
| --- | --- | --- |
| [List Testdriver Suites](actions/list-testdriver-suites.md) | read | Retrieves TestDriver suites from Dashcam. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Dashcam. |

