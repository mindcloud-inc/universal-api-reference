# <img src="https://images.mindcloud.co/apps/icons/dynosend_1776113832853.png" alt="Dynosend logo" width="28" height="28"> Dynosend: Universal API

Create campaigns, manage contacts, and send transactional messages

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dynosend/latest
- **Category:** Marketing
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dynosend.com
- **Vendor API docs:** https://developers.dynosend.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Blacklist](actions/check-blacklist.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dynosend/actions/check-blacklist/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

## Actions (31)

### Audience

| Action | Operation | Description |
| --- | --- | --- |
| [Get Audience](actions/get-audience.md) | read | Retrieves an audience from Dynosend. |
| [List Audiences](actions/list-audiences.md) | read | Retrieves audiences from Dynosend. |

### Blacklist Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add to Blacklist](actions/add-to-blacklist.md) | update | Adds a contact to the Dynosend blacklist. |
| [Check Blacklist](actions/check-blacklist.md) | read | Checks whether a contact is blacklisted in Dynosend. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Dynosend. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Dynosend. |
| [Pause Campaign](actions/pause-campaign.md) | update | Pauses a campaign in Dynosend. |
| [Resume Campaign](actions/resume-campaign.md) | update | Resumes a campaign in Dynosend. |
| [Start Campaign](actions/start-campaign.md) | update | Starts a campaign in Dynosend. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Tags by Email](actions/add-contact-tags-by-email.md) | update | Adds tags to a Dynosend contact by email address. |
| [Add Contact Tags by UID](actions/add-contact-tags-by-uid.md) | update | Adds tags to a Dynosend contact by UID. |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in Dynosend. |
| [Create Contact and Ignore Double Opt-In](actions/create-contact-ignore-double-opt-in.md) | create | Creates a new contact in Dynosend without double opt-in. |
| [Delete Contact by Email](actions/delete-contact-by-email.md) | delete | Deletes a Dynosend contact by email address. |
| [Delete Contact by UID](actions/delete-contact-by-uid.md) | delete | Deletes a Dynosend contact by UID. |
| [Find Duplicate Contacts by Email](actions/find-duplicate-contacts-by-email.md) | read | Finds duplicate contacts in Dynosend by email address. |
| [Get Contact by Email](actions/get-contact-by-email.md) | read | Retrieves a contact from Dynosend by email address. |
| [Get Contact by UID](actions/get-contact-by-uid.md) | read | Retrieves a contact from Dynosend by UID. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Dynosend. |
| [Subscribe Contact by Email](actions/subscribe-contact-by-email.md) | update | Subscribes a Dynosend contact by email address. |
| [Subscribe Contact by UID](actions/subscribe-contact-by-uid.md) | update | Subscribes a Dynosend contact by UID. |
| [Unsubscribe Contact by Email](actions/unsubscribe-contact-by-email.md) | update | Unsubscribes a Dynosend contact by email address. |
| [Unsubscribe Contact by UID](actions/unsubscribe-contact-by-uid.md) | update | Unsubscribes a Dynosend contact by UID. |
| [Update Contact by Email](actions/update-contact-by-email.md) | update | Updates a contact in Dynosend by email address. |
| [Update Contact by UID](actions/update-contact-by-uid.md) | update | Updates a contact in Dynosend by UID. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Send Contact Event by Email](actions/send-contact-event-by-email.md) | create | Creates an event in Dynosend for an email address. |
| [Send Contact Event by UID](actions/send-contact-event-by-uid.md) | create | Creates an event in Dynosend for a contact UID. |

### Push Device

| Action | Operation | Description |
| --- | --- | --- |
| [Register Push Device by Contact UID](actions/register-push-device-by-contact-uid.md) | create | Registers a push device in Dynosend by contact UID. |
| [Register Push Device by Email](actions/register-push-device-by-email.md) | create | Registers a push device in Dynosend by email address. |

### Transactional Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Transactional Message](actions/send-transactional-message.md) | create | Creates a transactional message in Dynosend. |
| [Send Transactional Message with External Content](actions/send-transactional-message-with-external-content.md) | create | Creates a transactional message in Dynosend with external content. |

