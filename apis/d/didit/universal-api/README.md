# <img src="https://images.mindcloud.co/apps/icons/didit_1774882981560.png" alt="Didit logo" width="28" height="28"> Didit: Universal API

Create verification workflows, run checks, and manage Didit sessions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/didit/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 44
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://didit.me
- **Vendor API docs:** https://docs.didit.me/api-reference/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Sessions](actions/list-sessions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/didit/actions/list-sessions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (44)

### Approvals

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session Review](actions/create-session-review.md) | create | Creates a new review for a session in Didit. |
| [List Session Reviews](actions/list-session-reviews.md) | read | Retrieves reviews for a session from Didit. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Add to Blocklist](actions/add-to-blocklist.md) | create | Adds an entry to the Didit blocklist. |
| [List Blocklist](actions/list-blocklist.md) | read | Retrieves blocklist entries from Didit. |
| [Remove from Blocklist](actions/remove-from-blocklist.md) | delete | Removes an entry from the Didit blocklist. |

### Emails

| Action | Operation | Description |
| --- | --- | --- |
| [Check Email Code](actions/check-email-code.md) | create | Checks an email verification code in Didit. |
| [Send Email Code](actions/send-email-code.md) | create | Sends an email verification code in Didit. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Create Questionnaire](actions/create-questionnaire.md) | create | Creates a new questionnaire in Didit. |
| [Delete Questionnaire](actions/delete-questionnaire.md) | delete | Deletes a questionnaire from Didit. |
| [Get Questionnaire](actions/get-questionnaire.md) | read | Retrieves a questionnaire from Didit. |
| [List Questionnaires](actions/list-questionnaires.md) | read | Retrieves questionnaires from Didit. |
| [Update Questionnaire](actions/update-questionnaire.md) | update | Updates an existing questionnaire in Didit. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credit Balance](actions/get-credit-balance.md) | read | Retrieves the credit balance from Didit. |
| [Top Up Credits](actions/top-up-credits.md) | create | Creates a credit top-up request in Didit. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Check Phone Code](actions/check-phone-code.md) | create | Checks a phone verification code in Didit. |
| [Send Phone Code](actions/send-phone-code.md) | create | Sends a phone verification code in Didit. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Age Estimation](actions/age-estimation.md) | create | Creates an age estimation report in Didit. |
| [AML Screening](actions/aml-screening.md) | create | Creates an AML screening report in Didit. |
| [Database Validation](actions/database-validation.md) | create | Creates a database validation report in Didit. |
| [Face Match](actions/face-match.md) | create | Creates a face match report in Didit. |
| [Face Search](actions/face-search.md) | create | Creates a face search report in Didit. |
| [ID Verification](actions/id-verification.md) | create | Creates an ID verification report in Didit. |
| [Passive Liveness](actions/passive-liveness.md) | create | Creates a passive liveness report in Didit. |
| [Proof of Address](actions/proof-of-address.md) | create | Creates a proof of address report in Didit. |

### Session

| Action | Operation | Description |
| --- | --- | --- |
| [Create Session](actions/create-session.md) | create | Creates a new verification session in Didit. |
| [Delete Session](actions/delete-session.md) | delete | Deletes a session from Didit. |
| [Generate Session PDF](actions/generate-session-pdf.md) | read | Retrieves a session PDF report from Didit. |
| [Import Shared Session](actions/import-shared-session.md) | create | Imports a shared session into Didit. |
| [List Sessions](actions/list-sessions.md) | read | Retrieves sessions from Didit. |
| [Retrieve Session](actions/retrieve-session.md) | read | Retrieves a session decision from Didit. |
| [Share Session](actions/share-session.md) | create | Creates a share token for a session in Didit. |
| [Update Session Status](actions/update-session-status.md) | update | Updates a session status in Didit. |

### Sessions

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Delete Sessions](actions/batch-delete-sessions.md) | delete | Deletes multiple sessions from Didit. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Delete Users](actions/batch-delete-users.md) | delete | Deletes multiple users from Didit. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Didit. |
| [List Users](actions/list-users.md) | read | Retrieves users from Didit. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Didit. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Get Webhook Configuration](actions/get-webhook-configuration.md) | read | Retrieves the webhook configuration from Didit. |
| [Update Webhook Configuration](actions/update-webhook-configuration.md) | update | Updates the webhook configuration in Didit. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create | Creates a new workflow in Didit. |
| [Delete Workflow](actions/delete-workflow.md) | delete | Deletes a workflow from Didit. |
| [Get Workflow](actions/get-workflow.md) | read | Retrieves a workflow from Didit. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows from Didit. |
| [Update Workflow](actions/update-workflow.md) | update | Updates an existing workflow in Didit. |

