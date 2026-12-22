# <img src="https://images.mindcloud.co/apps/icons/boost_1777641599958.png" alt="Boost logo" width="28" height="28"> Boost: Universal API

Boost.space centralizes company data, CRM, business operations, documents, tasks, and automation resources behind a workspace-specific REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/boost/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://boost.space
- **Vendor API docs:** https://apidoc.boost.space/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Activity](actions/get-activity.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boost/actions/get-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "activityId": 1
  }
}'
```

## Actions (30)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity](actions/get-activity.md) | read | Retrieves an activity type from Boost by ID. |
| [List Activities](actions/list-activities.md) | read | Retrieves activity types available in Boost. |

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get Address](actions/get-address.md) | read | Retrieves an address from Boost by ID. |
| [List Addresses](actions/list-addresses.md) | read | Retrieves address records available in Boost. |

### Appflow

| Action | Operation | Description |
| --- | --- | --- |
| [Get AppFlow](actions/get-appflow.md) | read | Retrieves an appflow from Boost by ID. |
| [List AppFlows](actions/list-appflows.md) | read | Retrieves appflow records available in Boost. |

### Automation Action

| Action | Operation | Description |
| --- | --- | --- |
| [Get Automation Action](actions/get-automation-action.md) | read | Retrieves an automation action from Boost by ID. |
| [List Automation Actions](actions/list-automation-actions.md) | read | Retrieves automation action records from Boost. |

### Automation Trigger

| Action | Operation | Description |
| --- | --- | --- |
| [Get Automation Trigger](actions/get-automation-trigger.md) | read | Retrieves an automation trigger from Boost by ID. |
| [List Automation Triggers](actions/list-automation-triggers.md) | read | Retrieves automation trigger records from Boost. |

### Business Case

| Action | Operation | Description |
| --- | --- | --- |
| [Get Business Case](actions/get-business-case.md) | read | Retrieves a business case from Boost by ID. |
| [List Business Cases](actions/list-business-cases.md) | read | Retrieves business case records from Boost. |

### Business Contract

| Action | Operation | Description |
| --- | --- | --- |
| [List Business Contracts](actions/list-business-contracts.md) | read | Retrieves business contract records from Boost. |

### Business Offer

| Action | Operation | Description |
| --- | --- | --- |
| [List Business Offers](actions/list-business-offers.md) | read | Retrieves business offer records from Boost. |

### Business Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Business Orders](actions/list-business-orders.md) | read | Retrieves business order records from Boost. |

### Chart

| Action | Operation | Description |
| --- | --- | --- |
| [List Charts](actions/list-charts.md) | read | Retrieves chart records available in Boost. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Boost by ID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contact records available in Boost. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields](actions/list-custom-fields.md) | read | Retrieves custom field records from Boost. |

### Custom Module

| Action | Operation | Description |
| --- | --- | --- |
| [Get Custom Module](actions/get-custom-module.md) | read | Retrieves a custom module from Boost by ID. |
| [List Custom Modules](actions/list-custom-modules.md) | read | Retrieves custom module records from Boost. |

### Dashboard

| Action | Operation | Description |
| --- | --- | --- |
| [List Dashboards](actions/list-dashboards.md) | read | Retrieves dashboard records available in Boost. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get File](actions/get-file.md) | read | Retrieves a file record from Boost by ID. |
| [List Files](actions/list-files.md) | read | Retrieves file records available in Boost. |

### Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Form](actions/get-form.md) | read | Retrieves a form from Boost by ID. |
| [List Forms](actions/list-forms.md) | read | Retrieves form records available in Boost. |

### Space

| Action | Operation | Description |
| --- | --- | --- |
| [Get Space](actions/get-space.md) | read | Retrieves a space from Boost by ID. |
| [List Spaces](actions/list-spaces.md) | read | Retrieves workspace records available in Boost. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Boost by ID. |
| [List Users](actions/list-users.md) | read | Finds users in Boost by search criteria. |

