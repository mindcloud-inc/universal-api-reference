# <img src="https://images.mindcloud.co/apps/icons/original_1773689967167.png" alt="Dotdigital logo" width="28" height="28"> Dotdigital: Universal API

Manage contacts, campaigns, and cross-channel marketing automation

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dotdigital/latest
- **Category:** Marketing
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dotdigital.com/
- **Vendor API docs:** https://developer.dotdigital.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Information](actions/get-account-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dotdigital/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Information](actions/get-account-information.md) | read | Retrieves account status information from Dotdigital. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create | Creates a new campaign in Dotdigital. |
| [Get All Campaigns With Filters](actions/get-all-campaigns-with-filters.md) | read | Retrieves campaigns from Dotdigital with optional filters. |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Dotdigital by ID. |
| [Get Campaign Summary](actions/get-campaign-summary.md) | read | Retrieves campaign reporting summary information from Dotdigital. |
| [Get Campaign With Details](actions/get-campaign-with-details.md) | read | Retrieves a campaign and its details from Dotdigital. |

### Campaign Send

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Send Status](actions/get-campaign-send-status.md) | read | Retrieves a campaign send status from Dotdigital by send ID. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contacts Based on Your Criteria](actions/get-contacts-based-on-your-criteria.md) | read | Finds contacts in Dotdigital by selected criteria. |
| [Retrieve a Contact by an Identifier](actions/retrieve-a-contact-by-an-identifier.md) | read | Retrieves a contact from Dotdigital by a specified identifier. |

### Contact Data Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact Data Fields](actions/get-contact-data-fields.md) | read | Retrieves contact data fields from Dotdigital. |

### Custom Identifier

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Custom Identifiers](actions/get-all-custom-identifiers.md) | read | Retrieves custom identifiers defined in Dotdigital. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form by ID](actions/get-form-by-id.md) | read | Retrieves a form from Dotdigital by ID. |
| [Get Forms](actions/get-forms.md) | read | Retrieves all account forms from Dotdigital. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Get List](actions/get-list.md) | read | Retrieves a list from Dotdigital by ID. |
| [Get Lists](actions/get-lists.md) | read | Retrieves all available lists from Dotdigital. |
| [Get Private Lists](actions/get-private-lists.md) | read | Retrieves all private lists from Dotdigital. |
| [Get Public Lists](actions/get-public-lists.md) | read | Retrieves all public lists from Dotdigital. |

### Preference

| Action | Operation | Description |
| --- | --- | --- |
| [Get Preferences](actions/get-preferences.md) | read | Retrieves preferences and preference categories from Dotdigital. |
| [Get Preferences for Contact](actions/get-preferences-for-contact.md) | read | Retrieves a contact's preference opt-ins from Dotdigital. |

### Program

| Action | Operation | Description |
| --- | --- | --- |
| [Get Program by ID](actions/get-program-by-id.md) | read | Retrieves a program from Dotdigital by ID. |
| [Get Programs](actions/get-programs.md) | read | Retrieves all account programs from Dotdigital. |

### Segment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Segments](actions/get-segments.md) | read | Retrieves all saved segments from Dotdigital. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Subscriptions for Contact](actions/get-subscriptions-for-contact.md) | read | Retrieves subscriptions for a contact from Dotdigital. |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create | Creates a new email campaign template in Dotdigital. |
| [Get Template by ID](actions/get-template-by-id.md) | read | Retrieves an email campaign template from Dotdigital by ID. |
| [Get Templates](actions/get-templates.md) | read | Retrieves email campaign templates from Dotdigital. |

