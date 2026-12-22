# <img src="https://images.mindcloud.co/apps/icons/odoo-new_1775832846998.png" alt="Odoo logo" width="28" height="28"> Odoo: Universal API

Odoo JSON-2 API integration for reading and mutating ERP records across core business models.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/odoo/latest
- **Category:** Commerce / ERP
- **Actions:** 76
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.odoo.com
- **Vendor API docs:** https://www.odoo.com/documentation/19.0/developer/reference/external_api.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/odoo/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (76)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from Odoo. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contacts](actions/create-contacts.md) | create | Creates new contacts in Odoo. |
| [Create Departments](actions/create-departments.md) | create | Creates new departments in Odoo. |
| [Create Job Positions](actions/create-job-positions.md) | create | Creates new job positions in Odoo. |
| [Delete Contacts](actions/delete-contacts.md) | delete | Deletes contacts from Odoo. |
| [Delete Departments](actions/delete-departments.md) | delete | Deletes departments from Odoo. |
| [Delete Job Positions](actions/delete-job-positions.md) | delete | Deletes job positions from Odoo. |
| [Get Contacts By IDs](actions/get-contacts-by-ids.md) | read | Retrieves contacts by ID from Odoo. |
| [Get Departments By IDs](actions/get-departments-by-ids.md) | read | Retrieves departments by ID from Odoo. |
| [Get Job Positions By IDs](actions/get-job-positions-by-ids.md) | read | Retrieves job positions by ID from Odoo. |
| [List Access Controls](actions/list-access-controls.md) | read | Retrieves access controls from Odoo. |
| [List Access Rules](actions/list-access-rules.md) | read | Retrieves access rules from Odoo. |
| [List Departments](actions/list-accounts.md) | read | Retrieves departments from Odoo. |
| [List Action Windows](actions/list-action-windows.md) | read | Retrieves action windows from Odoo. |
| [List Activities](actions/list-activities.md) | read | Retrieves activities from Odoo. |
| [List Activity Types](actions/list-activity-types.md) | read | Retrieves activity types from Odoo. |
| [List Bank Accounts](actions/list-bank-accounts.md) | read | Retrieves bank accounts from Odoo. |
| [List Blacklisted Emails](actions/list-blacklisted-emails.md) | read | Retrieves blacklisted emails from Odoo. |
| [List Blacklisted Phone Numbers](actions/list-blacklisted-phone-numbers.md) | read | Retrieves blacklisted phone numbers from Odoo. |
| [List System Parameters](actions/list-campaigns.md) | read | Retrieves system parameters from Odoo. |
| [List Channel Members](actions/list-channel-members.md) | read | Retrieves channel members from Odoo. |
| [List Contact Tags](actions/list-contact-tags.md) | read | Retrieves contact tags from Odoo. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Odoo. |
| [List Contract Types](actions/list-contract-types.md) | read | Retrieves contract types from Odoo. |
| [List Countries](actions/list-countries.md) | read | Retrieves countries from Odoo. |
| [List Country Groups](actions/list-country-groups.md) | read | Retrieves country groups from Odoo. |
| [List Country States](actions/list-country-states.md) | read | Retrieves country states from Odoo. |
| [List Currency Rates](actions/list-currency-rates.md) | read | Retrieves currency rates from Odoo. |
| [List Departure Reasons](actions/list-departure-reasons.md) | read | Retrieves departure reasons from Odoo. |
| [List Discussion Categories](actions/list-discussion-categories.md) | read | Retrieves discussion categories from Odoo. |
| [List Discussion Channels](actions/list-discussion-channels.md) | read | Retrieves discussion channels from Odoo. |
| [List Email Aliases](actions/list-email-aliases.md) | read | Retrieves email aliases from Odoo. |
| [List Email Domains](actions/list-email-domains.md) | read | Retrieves email domains from Odoo. |
| [List Email Templates](actions/list-email-templates.md) | read | Retrieves email templates from Odoo. |
| [List Employee Categories](actions/list-employee-categories.md) | read | Retrieves employee categories from Odoo. |
| [List Employee Locations](actions/list-employee-locations.md) | read | Retrieves employee locations from Odoo. |
| [List Employee Skills](actions/list-employee-skills.md) | read | Retrieves employee skills from Odoo. |
| [List Employees](actions/list-employees.md) | read | Retrieves employees from Odoo. |
| [List Field Selections](actions/list-field-selections.md) | read | Retrieves field selections from Odoo. |
| [List Job Positions](actions/list-job-positions.md) | read | Retrieves job positions from Odoo. |
| [List Attachments](actions/list-journal-entries.md) | read | Retrieves attachments from Odoo. |
| [List Messages](actions/list-journal-entry-lines.md) | read | Retrieves messages from Odoo. |
| [List Scheduled Actions](actions/list-leads.md) | read | Retrieves scheduled actions from Odoo. |
| [List Logs](actions/list-logs.md) | read | Retrieves logs from Odoo. |
| [List Mail Servers](actions/list-mail-servers.md) | read | Retrieves mail servers from Odoo. |
| [List Message Notifications](actions/list-message-notifications.md) | read | Retrieves message notifications from Odoo. |
| [List Message Subtypes](actions/list-message-subtypes.md) | read | Retrieves message subtypes from Odoo. |
| [List Model Constraints](actions/list-model-constraints.md) | read | Retrieves model constraints from Odoo. |
| [List Module Categories](actions/list-module-categories.md) | read | Retrieves module categories from Odoo. |
| [List Models](actions/list-payment-terms.md) | read | Retrieves models from Odoo. |
| [List Planning Roles](actions/list-planning-roles.md) | read | Retrieves planning roles from Odoo. |
| [List Planning Shifts](actions/list-planning-shifts.md) | read | Retrieves planning shifts from Odoo. |
| [List Views](actions/list-pricelists.md) | read | Retrieves views from Odoo. |
| [List Model Data](actions/list-product-categories.md) | read | Retrieves model data from Odoo. |
| [List Modules](actions/list-product-templates.md) | read | Retrieves modules from Odoo. |
| [List Model Fields](actions/list-products.md) | read | Retrieves model fields from Odoo. |
| [List Industries](actions/list-purchase-order-lines.md) | read | Retrieves industries from Odoo. |
| [List Groups](actions/list-purchase-orders.md) | read | Retrieves groups from Odoo. |
| [List Resource Calendars](actions/list-resource-calendars.md) | read | Retrieves resource calendars from Odoo. |
| [List Resume Line Types](actions/list-resume-line-types.md) | read | Retrieves resume line types from Odoo. |
| [List Resume Lines](actions/list-resume-lines.md) | read | Retrieves resume lines from Odoo. |
| [List Languages](actions/list-sales-order-lines.md) | read | Retrieves languages from Odoo. |
| [List Currencies](actions/list-sales-orders.md) | read | Retrieves currencies from Odoo. |
| [List Sequences](actions/list-sequences.md) | read | Retrieves sequences from Odoo. |
| [List Server Actions](actions/list-server-actions.md) | read | Retrieves server actions from Odoo. |
| [List Shift Templates](actions/list-shift-templates.md) | read | Retrieves shift templates from Odoo. |
| [List Skill Levels](actions/list-skill-levels.md) | read | Retrieves skill levels from Odoo. |
| [List Skill Types](actions/list-skill-types.md) | read | Retrieves skill types from Odoo. |
| [List Skills](actions/list-skills.md) | read | Retrieves skills from Odoo. |
| [List Menus](actions/list-supplier-infos.md) | read | Retrieves menus from Odoo. |
| [List Work Details](actions/list-work-details.md) | read | Retrieves work details from Odoo. |
| [List Work Locations](actions/list-work-locations.md) | read | Retrieves work locations from Odoo. |
| [Update Contacts](actions/update-contacts.md) | update | Updates existing contacts in Odoo. |
| [Update Departments](actions/update-departments.md) | update | Updates existing departments in Odoo. |
| [Update Job Positions](actions/update-job-positions.md) | update | Updates existing job positions in Odoo. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Odoo. |

