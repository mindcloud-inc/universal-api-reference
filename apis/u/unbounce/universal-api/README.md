# <img src="https://images.mindcloud.co/apps/icons/unbounce-logo-png-transparent_1772724485745.png" alt="Unbounce logo" width="28" height="28"> Unbounce: Universal API

Build landing pages, launch popups, run tests, and optimize conversions.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/unbounce/latest
- **Category:** Marketing
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://unbounce.com
- **Vendor API docs:** https://developer.unbounce.com/api_reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Accounts](actions/list-accounts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unbounce/actions/list-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (18)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Accounts](actions/list-accounts.md) | read | Retrieves the accounts collection from Unbounce. |
| [Retrieve Account](actions/retrieve-account.md) | read | Retrieves details for an Unbounce account. |

### Form Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Page Form Fields](actions/list-page-form-fields.md) | read | Retrieves form fields across all variants of an Unbounce page. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page Lead](actions/create-page-lead.md) | create | Creates a lead for an Unbounce page. |
| [Delete Page Lead](actions/delete-page-lead.md) | delete | Deletes a specific lead from an Unbounce page. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a specific lead from Unbounce. |
| [Get Page Lead](actions/get-page-lead.md) | read | Retrieves a specific lead from an Unbounce page. |
| [List Page Leads](actions/list-page-leads.md) | read | Retrieves leads for an Unbounce page. |

### Lead Deletion Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead Deletion Request](actions/create-lead-deletion-request.md) | create | Creates an asynchronous lead deletion request in Unbounce. |
| [Retrieve Lead Deletion Request](actions/retrieve-lead-deletion-request.md) | read | Retrieves a lead deletion request from Unbounce. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Pages](actions/list-account-pages.md) | read | Retrieves pages for a specified Unbounce account. |
| [List Page Group Pages](actions/list-page-group-pages.md) | read | Retrieves pages for an Unbounce page group. |
| [List Pages](actions/list-pages.md) | read | Retrieves all accessible pages from Unbounce. |
| [List Sub Account Pages](actions/list-sub-account-pages.md) | read | Retrieves pages for an Unbounce sub-account. |
| [Retrieve Page](actions/retrieve-page.md) | read | Retrieves details for an Unbounce page. |

### Page Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Sub Account Page Groups](actions/list-sub-account-page-groups.md) | read | Retrieves page groups for an Unbounce sub-account. |

### Sub Account

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Sub Accounts](actions/list-account-sub-accounts.md) | read | Retrieves sub-accounts for a specified Unbounce account. |
| [Retrieve Sub Account](actions/retrieve-sub-account.md) | read | Retrieves details for an Unbounce sub-account. |

