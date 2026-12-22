# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-08-as-14_1775668710746.png" alt="Get Website Report logo" width="28" height="28"> Get Website Report: Universal API

Run website audits, retrieve generated reports, manage saved report customization, and perform account flows for Get Website Report.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/getWebsiteReport/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getwebsite.report
- **Vendor API docs:** https://app.getwebsite.report/login

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/getWebsiteReport/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Consume License](actions/consume-license.md) | update |  |
| [Get Report](actions/get-report.md) | read |  |
| [Get Report Customization](actions/get-report-customization.md) | read |  |
| [List User Reports](actions/list-user-reports.md) | read |  |
| [Log In with Google](actions/log-in-with-google.md) | create |  |
| [Login Account](actions/login-account.md) | create |  |
| [Reset Password](actions/reset-password.md) | update |  |
| [Send Password Reset Email](actions/send-password-reset-email.md) | create |  |
| [Sign Up Account](actions/sign-up-account.md) | create |  |
| [Start Audit](actions/start-audit.md) | create |  |
| [Update Report Customization](actions/update-report-customization.md) | update |  |
| [Verify Email Token](actions/verify-email-token.md) | read |  |
| [Verify Reset Token](actions/verify-reset-token.md) | read |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

