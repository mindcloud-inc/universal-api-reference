# <img src="https://images.mindcloud.co/apps/icons/raisely_1773623610471.png" alt="Raisely logo" width="28" height="28"> Raisely: Universal API

Manage Raisely campaigns, profiles, donations, users, and subscriptions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/raisely/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.raisely.com/
- **Vendor API docs:** https://developers.raisely.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Campaigns](actions/list-campaigns.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/raisely/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign](actions/get-campaign.md) | read | Retrieves a campaign from Raisely. |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves campaigns from Raisely. |
| [Update Campaign](actions/update-campaign.md) | update | Updates an existing campaign in Raisely. |

### Donation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Donation](actions/create-donation.md) | create | Creates a new donation in Raisely. |
| [Get Donation](actions/get-donation.md) | read | Retrieves a donation from Raisely. |
| [List Campaign Donations](actions/list-campaign-donations.md) | read | Retrieves donations from a Raisely campaign. |
| [List Donations](actions/list-donations.md) | read | Retrieves donations from Raisely. |
| [List Subscription Donations](actions/list-subscription-donations.md) | read | Retrieves donations from a Raisely subscription. |
| [Resend Donation Receipt](actions/resend-donation-receipt.md) | update | Resends a donation receipt from Raisely. |
| [Update Donation](actions/update-donation.md) | update | Updates an existing donation in Raisely. |

### Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Profile Members](actions/list-profile-members.md) | read | Retrieves members from a Raisely profile. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Profile](actions/get-profile.md) | read | Retrieves a profile from Raisely. |
| [List Campaign Profiles](actions/list-campaign-profiles.md) | read | Retrieves profiles from a Raisely campaign. |
| [List Profiles](actions/list-profiles.md) | read | Retrieves profiles from Raisely. |
| [Update Profile](actions/update-profile.md) | update | Updates an existing profile in Raisely. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Subscription](actions/create-subscription.md) | create | Creates a new subscription in Raisely. |
| [Get Subscription](actions/get-subscription.md) | read | Retrieves a subscription from Raisely. |
| [List Campaign Subscriptions](actions/list-campaign-subscriptions.md) | read | Retrieves subscriptions from a Raisely campaign. |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from Raisely. |
| [Update Subscription](actions/update-subscription.md) | update | Updates an existing subscription in Raisely. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get User](actions/get-user.md) | read | Retrieves a user from Raisely. |
| [List Users](actions/list-users.md) | read | Retrieves users from Raisely. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Raisely. |
| [Upsert User](actions/upsert-user.md) | update | Finds a user in Raisely, or creates one if no match is found. |

