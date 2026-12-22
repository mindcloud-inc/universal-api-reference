# <img src="https://images.mindcloud.co/apps/icons/channels_1776860666505.png" alt="Channels logo" width="28" height="28"> Channels: Universal API

Channels is a business phone system and call center platform for managing users, contacts, phone numbers, calls, recordings, finance data, reports, and related phone operations through the Channels REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/channels/latest
- **Category:** Support / Contact Center
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.channels.app/
- **Vendor API docs:** https://developers.channels.app/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/channels/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Activities

| Action | Operation | Description |
| --- | --- | --- |
| [Get Contact History](actions/get-contact-history.md) | read | Retrieves contact history from Channels. |

### Calls

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call](actions/get-call.md) | read | Retrieves a call from Channels. |
| [List Calls](actions/list-calls.md) | read | Retrieves calls from Channels. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Add Or Update Contact Details](actions/add-or-update-contact-details.md) | update | Updates contact details in Channels, or creates them if missing. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from Channels. |
| [Edit Contact Details](actions/edit-contact-details.md) | update | Updates existing contact details in Channels. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Channels. |
| [Get Contact Details](actions/get-contact-details.md) | read | Retrieves contact details from Channels. |
| [Import Contact](actions/import-contact.md) | create | Imports a contact into Channels. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Channels. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Channels. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Note](actions/add-contact-note.md) | create | Creates a contact note in Channels. |

### Phone Numbers

| Action | Operation | Description |
| --- | --- | --- |
| [Add Contact Alternative MSISDN](actions/add-contact-alternative-msisdn.md) | create | Creates an alternative contact phone number in Channels. |
| [Block MSISDN](actions/block-msisdn.md) | create | Blocks a phone number in Channels. |
| [Delete Contact Alternative MSISDN](actions/delete-contact-alternative-msisdn.md) | delete | Deletes an alternative contact phone number from Channels. |
| [Get Number Do Not Call History](actions/get-number-do-not-call-history.md) | read | Retrieves do-not-call history for a phone number in Channels. |
| [List Contact Alternative MSISDNs](actions/list-contact-alternative-msisd-ns.md) | read | Retrieves alternative contact phone numbers from Channels. |
| [List Do Not Call History](actions/list-do-not-call-history.md) | read | Retrieves do-not-call history from Channels. |
| [List Phone Numbers](actions/list-phone-numbers.md) | read | Retrieves phone numbers from Channels. |
| [Set Inbound Call Forwarding](actions/set-inbound-call-forwarding.md) | update | Updates inbound call forwarding for a phone number in Channels. |
| [Unblock MSISDN](actions/unblock-msisdn.md) | delete | Unblocks a phone number in Channels. |

### Recordings

| Action | Operation | Description |
| --- | --- | --- |
| [Create Public Recording Link](actions/create-public-recording-link.md) | create | Creates a public recording link in Channels. |
| [Create Recordings Archive Link](actions/create-recordings-archive-link.md) | create | Creates a recordings archive link in Channels. |
| [Delete Public Recording Link](actions/delete-public-recording-link.md) | delete | Deletes a public recording link from Channels. |
| [List Public Recording Links](actions/list-public-recording-links.md) | read | Retrieves public recording links from Channels. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Stats](actions/get-user-stats.md) | read | Retrieves account user statistics from Channels. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Check User Exists](actions/check-user-exists.md) | read | Finds whether a user exists in Channels by email address. |
| [Disable User](actions/disable-user.md) | update | Disables a user in Channels. |
| [Enable User](actions/enable-user.md) | update | Enables a user in Channels. |
| [List Users](actions/list-users.md) | read | Retrieves users from Channels. |

