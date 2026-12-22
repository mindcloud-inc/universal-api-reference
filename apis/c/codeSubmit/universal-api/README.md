# <img src="https://images.mindcloud.co/apps/icons/id-cxyms9sm-logos_1775150809560.png" alt="CodeSubmit logo" width="28" height="28"> CodeSubmit: Universal API

Create assessments, invite candidates, and track interview results

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/codeSubmit/latest
- **Category:** Human Resources / Recruiting
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.codesubmit.io
- **Vendor API docs:** https://www.codesubmit.io/integrations/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeSubmit/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Candidates

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Candidate](actions/invite-candidate.md) | create |  |
| [List Candidates](actions/list-candidates.md) | read |  |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Settings](actions/get-company-settings.md) | read |  |
| [Update Company](actions/update-company.md) | update |  |
| [Update Company Settings](actions/update-company-settings.md) | update |  |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Billing Customer](actions/get-billing-customer.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Integration](actions/create-integration.md) | create |  |
| [Create Talent Boost](actions/create-talent-boost.md) | create |  |
| [Create Talent Job](actions/create-talent-job.md) | create |  |
| [Delete Integration](actions/delete-integration.md) | delete |  |
| [Get Talent Settings](actions/get-talent-settings.md) | read |  |
| [List Integrations](actions/list-integrations.md) | read |  |
| [List Talent Jobs](actions/list-talent-jobs.md) | read |  |
| [Open Billing Portal](actions/open-billing-portal.md) | create |  |
| [Update Integration](actions/update-integration.md) | update |  |
| [Update Talent Settings](actions/update-talent-settings.md) | update |  |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Subscription](actions/cancel-subscription.md) | delete |  |
| [Get Subscription](actions/get-subscription.md) | read |  |
| [Update Subscription](actions/update-subscription.md) | update |  |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [Create CodePair Template](actions/create-code-pair-template.md) | create |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Change My Password](actions/change-my-password.md) | update |  |
| [Create Assessment](actions/create-assessment.md) | create |  |
| [Create Bytes Assessment](actions/create-bytes-assessment.md) | create |  |
| [Create CodePair Session](actions/create-code-pair-session.md) | create |  |
| [Get Applicants Stats](actions/get-applicants-stats.md) | read |  |
| [Get Candidate Invite Trend](actions/get-candidate-invite-trend.md) | read |  |
| [Get Candidates Completed Stats](actions/get-candidates-completed-stats.md) | read |  |
| [Get Candidates Invited Stats](actions/get-candidates-invited-stats.md) | read |  |
| [Get My Settings](actions/get-my-settings.md) | read |  |
| [List Assessments](actions/list-assessments.md) | read |  |
| [List Library Challenges](actions/list-library-challenges.md) | read |  |
| [List Quick Create Languages](actions/list-quick-create-languages.md) | read |  |
| [Quick Create CodePair](actions/quick-create-code-pair.md) | create |  |
| [Request Library Challenge](actions/request-library-challenge.md) | create |  |
| [Update My Settings](actions/update-my-settings.md) | update |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Invite Users](actions/bulk-invite-users.md) | create |  |
| [Get Current User](actions/get-current-user.md) | read |  |
| [Invite Company User](actions/invite-company-user.md) | create |  |
| [List Company Users](actions/list-company-users.md) | read |  |

