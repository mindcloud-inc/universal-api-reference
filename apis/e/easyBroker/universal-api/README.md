# <img src="https://images.mindcloud.co/apps/icons/easy-broker_1773944644173.png" alt="EasyBroker logo" width="28" height="28"> EasyBroker: Universal API

Manage properties, contacts, and listings in EasyBroker

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/easyBroker/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.easybroker.com
- **Vendor API docs:** https://dev.easybroker.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Property Types](actions/list-property-types.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyBroker/actions/list-property-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Agency

| Action | Operation | Description |
| --- | --- | --- |
| [List Agencies](actions/list-agencies.md) | read | Retrieves active partner agencies from EasyBroker. |
| [Retrieve Agency](actions/retrieve-agency.md) | read | Retrieves a connected agency from EasyBroker. |

### Agency Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Update Agency Integration](actions/update-agency-integration.md) | update | Updates an agency integration status in EasyBroker. |

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Agent](actions/retrieve-agent.md) | read | Retrieves an agent from EasyBroker. |

### Collaboration

| Action | Operation | Description |
| --- | --- | --- |
| [List Collaborations](actions/list-collaborations.md) | read | Retrieves collaborations from EasyBroker. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from EasyBroker. |
| [Retrieve Contact](actions/retrieve-contact.md) | read | Retrieves a contact from EasyBroker. |

### Contact Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact Request](actions/create-contact-request.md) | create | Creates or updates a property contact request in EasyBroker. |
| [List Contact Requests](actions/list-contact-requests.md) | read | Retrieves contact requests from EasyBroker. |

### Listing Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Property Listing Statuses](actions/list-property-listing-statuses.md) | read | Retrieves property listing statuses from EasyBroker. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Location](actions/retrieve-location.md) | read | Retrieves location details from EasyBroker. |

### Mls Property

| Action | Operation | Description |
| --- | --- | --- |
| [List MLS Properties](actions/list-mls-properties.md) | read | Retrieves MLS properties from EasyBroker. |
| [Retrieve MLS Property](actions/retrieve-mls-property.md) | read | Retrieves an MLS property from EasyBroker. |

### Partner Contact Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Partner Contact Request](actions/create-partner-contact-request.md) | create | Creates a partner contact request in EasyBroker. |
| [List Partner Contact Requests](actions/list-partner-contact-requests.md) | read | Retrieves partner contact requests from EasyBroker. |

### Partner Listing Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Partner Property Listing Statuses](actions/list-partner-property-listing-statuses.md) | read | Retrieves partner property listing statuses from EasyBroker. |

### Partner Property

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Partner Property](actions/retrieve-partner-property.md) | read | Retrieves a property linked to your integration in EasyBroker. |

### Property

| Action | Operation | Description |
| --- | --- | --- |
| [Create Property](actions/create-property.md) | create | Creates a new property in EasyBroker. |
| [List Properties](actions/list-properties.md) | read | Retrieves properties from EasyBroker. |
| [Retrieve Property](actions/retrieve-property.md) | read | Retrieves a property from EasyBroker. |
| [Update Property](actions/update-property.md) | update | Updates an existing property in EasyBroker. |

### Property Feature

| Action | Operation | Description |
| --- | --- | --- |
| [List Property Features](actions/list-property-features.md) | read | Retrieves property features from EasyBroker. |

### Property Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Update Property Integration](actions/update-property-integration.md) | update | Updates a property integration status in EasyBroker. |

### Property Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Property Types](actions/list-property-types.md) | read | Retrieves property types from EasyBroker. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves active users from EasyBroker. |

