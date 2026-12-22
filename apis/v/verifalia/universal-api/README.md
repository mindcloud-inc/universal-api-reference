# <img src="https://images.mindcloud.co/apps/icons/verifalia_1774637924192.png" alt="Verifalia logo" width="28" height="28"> Verifalia: Universal API

Email verification and mailing-list cleaning platform with credits, validation jobs, and team-management APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/verifalia/latest
- **Category:** Marketing
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://verifalia.com
- **Vendor API docs:** https://verifalia.com/developers

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Credits Balance](actions/get-credits-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/get-credits-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Client Certificate

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User Certificate](actions/delete-user-certificate.md) | delete | Deletes a user certificate from Verifalia. |
| [List User Certificates](actions/list-user-certificates.md) | read | Retrieves user certificates from Verifalia. |
| [Upload User Certificate](actions/upload-user-certificate.md) | create | Uploads a user certificate to Verifalia. |

### Contact Method

| Action | Operation | Description |
| --- | --- | --- |
| [Activate Contact Method](actions/activate-contact-method.md) | update | Activates a contact method in Verifalia. |
| [Create Contact Method](actions/create-contact-method.md) | create | Creates a new contact method in Verifalia. |
| [Delete Contact Method](actions/delete-contact-method.md) | delete | Deletes an existing contact method from Verifalia. |
| [Get Contact Method](actions/get-contact-method.md) | read | Retrieves a contact method from Verifalia. |
| [List Contact Methods](actions/list-contact-methods.md) | read | Retrieves contact methods from Verifalia. |
| [Update Contact Method](actions/update-contact-method.md) | update | Updates an existing contact method in Verifalia. |

### Credit Balance

| Action | Operation | Description |
| --- | --- | --- |
| [Get Credits Balance](actions/get-credits-balance.md) | read | Retrieves the current credits balance from Verifalia. |

### Daily Credit Usage

| Action | Operation | Description |
| --- | --- | --- |
| [Get Daily Credit Usage](actions/get-daily-credit-usage.md) | read | Retrieves daily credit usage from Verifalia. |

### Email Validation Job

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Validation Job](actions/delete-validation-job.md) | delete | Deletes an email validation job from Verifalia. |
| [Get Validation Job](actions/get-validation-job.md) | read | Retrieves an email validation job from Verifalia. |
| [Import Validation File](actions/import-validation-file.md) | create | Creates a new email validation job from a file in Verifalia. |
| [List Validation Jobs](actions/list-validation-jobs.md) | read | Retrieves email validation jobs from Verifalia. |
| [Submit Validation Job](actions/submit-validation-job.md) | create | Creates a new email validation job in Verifalia. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Verifalia. |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from Verifalia. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Verifalia. |
| [List Users](actions/list-users.md) | read | Retrieves users from Verifalia. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Verifalia. |

### Validation Entry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Validation Job Entry](actions/get-validation-job-entry.md) | read | Retrieves an entry from an email validation job in Verifalia. |
| [List Validation Job Entries](actions/list-validation-job-entries.md) | read | Retrieves entries from an email validation job in Verifalia. |

### Validation Export

| Action | Operation | Description |
| --- | --- | --- |
| [Export Validation Job Entries](actions/export-validation-job-entries.md) | read | Retrieves exported email validation entries from Verifalia. |

### Validation Overview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Validation Job Overview](actions/get-validation-job-overview.md) | read | Retrieves an email validation job overview from Verifalia. |

