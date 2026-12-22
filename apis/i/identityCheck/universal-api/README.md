# <img src="https://images.mindcloud.co/apps/icons/identity-check_1774549381061.png" alt="IdentityCheck logo" width="28" height="28"> IdentityCheck: Universal API

Create verifications, run KYB checks, and manage onboarding forms

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/identityCheck/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://identity.stackgo.io
- **Vendor API docs:** https://stackgo.notion.site/How-to-Generate-an-IdentityCheck-API-Key-38a12805b43249a480a96b346c491740

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Verifications](actions/list-verifications.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/identityCheck/actions/list-verifications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Verification](actions/cancel-verification.md) | delete |  |
| [Create Direct Verification](actions/create-direct-verification.md) | create |  |
| [Create Pre-Verification Setting](actions/create-pre-verification-setting.md) | create |  |
| [Get Pre-Verification Setting](actions/get-pre-verification-setting.md) | read |  |
| [Get Public Verification](actions/get-public-verification.md) | read |  |
| [Get Verification](actions/get-verification.md) | read |  |
| [List Pre-Verification Settings](actions/list-pre-verification-settings.md) | read |  |
| [List Verifications](actions/list-verifications.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Proof Of Address](actions/validate-proof-of-address.md) | create |  |

### Form Submissions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Admin Response](actions/get-admin-response.md) | read |  |
| [Submit Public Onboarding Form](actions/submit-public-onboarding-form.md) | create |  |
| [Submit Public Response](actions/submit-public-response.md) | create |  |
| [Submit Tranche 2 Consent](actions/submit-tranche2-consent.md) | create |  |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form](actions/create-form.md) | create |  |
| [Get Form](actions/get-form.md) | read |  |
| [Get Public Onboarding Form](actions/get-public-onboarding-form.md) | read |  |
| [Get Public Response](actions/get-public-response.md) | read |  |
| [List Forms](actions/list-forms.md) | read |  |
| [Update Form](actions/update-form.md) | update |  |

### Integrations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Integration Settings](actions/get-webhook-integration-settings.md) | read |  |
| [Request Webhook Portal](actions/request-webhook-portal.md) | create |  |
| [Update Webhook Integration Settings](actions/update-webhook-integration-settings.md) | update |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Generate KYB Report](actions/generate-kyb-report.md) | create |  |
| [Get Verification Chart](actions/get-verification-chart.md) | read |  |

