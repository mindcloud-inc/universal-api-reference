# <img src="https://images.mindcloud.co/apps/icons/bonusly_1782741409254.png" alt="Bonusly logo" width="28" height="28"> Bonusly: Universal API

Bonusly is an employee recognition and rewards platform for peer-to-peer recognition, incentives, and engagement.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bonusly/latest
- **Category:** Human Resources / HRIS
- **Actions:** 46
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bonusly.com/
- **Vendor API docs:** https://docs.bonus.ly/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Me](actions/me.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (46)

### Achievement

| Action | Operation | Description |
| --- | --- | --- |
| [List Achievements](actions/list-achievements.md) | read | Retrieves achievements from Bonusly. |
| [List User Achievements](actions/list-user-achievements.md) | read | Retrieves achievements for a Bonusly user. |

### Analytics Leaderboard

| Action | Operation | Description |
| --- | --- | --- |
| [Leaderboards](actions/leaderboards.md) | read | Retrieves leaderboard analytics from Bonusly. |

### Analytics Trend

| Action | Operation | Description |
| --- | --- | --- |
| [Trends](actions/trends.md) | read | Retrieves trend analytics from Bonusly. |

### Analytics Word

| Action | Operation | Description |
| --- | --- | --- |
| [Get Popular Words](actions/get-popular-words.md) | read | Retrieves popular words analytics from Bonusly. |

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [List API Keys](actions/list-api-keys.md) | read | Retrieves API keys from Bonusly. |

### Bonus

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bonus](actions/create-bonus.md) | create | Creates a new bonus in Bonusly. |
| [List Bonuses](actions/list-bonuses.md) | read | Retrieves bonuses from Bonusly. |
| [List User Bonuses](actions/list-user-bonuses.md) | read | Retrieves bonuses for a Bonusly user. |
| [Retrieve Bonus](actions/retrieve-bonus.md) | read | Retrieves a bonus from Bonusly. |

### Bonus Feed

| Action | Operation | Description |
| --- | --- | --- |
| [XML List Bonuses](actions/xml-list-bonuses.md) | read | Retrieves bonuses from Bonusly as an Atom feed. |

### Custom Reward Redemption

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Custom Reward Redemptions](actions/approve-custom-reward-redemptions.md) | update | Approves custom reward redemptions in Bonusly. |
| [Fulfill Custom Reward Redemptions](actions/fulfill-custom-reward-redemptions.md) | update | Fulfills custom reward redemptions in Bonusly. |
| [List Custom Rewards Redemptions](actions/list-custom-rewards-redemptions.md) | read | Retrieves custom reward redemptions from Bonusly. |

### Participation Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Participation Rates](actions/get-participation-rates.md) | read | Retrieves participation rates from Bonusly. |

### Recognition Add-on

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recognition Add-ons](actions/get-recognition-add-ons.md) | read | Retrieves recognition add-on analytics from Bonusly. |

### Recognition Hashtag

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Value Hashtags Received](actions/get-company-value-hashtags-received.md) | read | Retrieves company value hashtag analytics from Bonusly. |
| [Get Hashtags Received](actions/get-hashtags-received.md) | read | Retrieves received hashtag analytics from Bonusly. |

### Recognition Points

| Action | Operation | Description |
| --- | --- | --- |
| [Get Points Received](actions/get-points-received.md) | read | Retrieves received points analytics from Bonusly. |

### Recognition Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recognition Rates](actions/get-recognition-rates.md) | read | Retrieves recognition rates from Bonusly. |

### Recognition Received

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recognition Received](actions/get-recognition-received.md) | read | Retrieves received recognition analytics from Bonusly. |

### Recognition User Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Count](actions/get-user-count.md) | read | Retrieves recognition user counts from Bonusly. |

### Redemption

| Action | Operation | Description |
| --- | --- | --- |
| [Create Redemption](actions/create-redemption.md) | create | Creates a redemption for a Bonusly user. |
| [List Redemptions](actions/list-redemptions.md) | read | Retrieves redemptions from Bonusly. |
| [List User Redemptions](actions/list-user-redemptions.md) | read | Retrieves redemptions for a Bonusly user. |
| [Retrieve Redemption](actions/retrieve-redemption.md) | read | Retrieves a redemption from Bonusly. |

### Reward

| Action | Operation | Description |
| --- | --- | --- |
| [List Rewards](actions/list-rewards.md) | read | Retrieves rewards from Bonusly. |
| [Retrieve Reward](actions/retrieve-reward.md) | read | Retrieves a reward from Bonusly. |

### Scim Schema

| Action | Operation | Description |
| --- | --- | --- |
| [List SCIM Schemas](actions/list-scim-schemas.md) | read | Retrieves SCIM schemas from Bonusly. |

### Scim Service Provider Config

| Action | Operation | Description |
| --- | --- | --- |
| [Get SCIM Metadata](actions/get-scim-metadata.md) | read | Retrieves SCIM service provider metadata from Bonusly. |

### Scim User

| Action | Operation | Description |
| --- | --- | --- |
| [SCIM Activate Or Deactivate User](actions/scim-activate-or-deactivate-user.md) | delete | Activates or deactivates a SCIM user in Bonusly. |
| [SCIM Create User](actions/scim-create-user.md) | create | Creates a new SCIM user in Bonusly. |
| [SCIM List Users](actions/scim-list-users.md) | read | Retrieves SCIM users from Bonusly. |
| [SCIM Retrieve User](actions/scim-retrieve-user.md) | read | Retrieves a SCIM user from Bonusly. |
| [SCIM Update User](actions/scim-update-user.md) | update | Updates an existing SCIM user in Bonusly. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Admin Create User](actions/admin-create-user.md) | create | Creates a new user in Bonusly. |
| [Admin Deactivate User](actions/admin-deactivate-user.md) | delete | Deactivates an existing user in Bonusly. |
| [Admin Update User](actions/admin-update-user.md) | update | Updates an existing user in Bonusly. |
| [List Users](actions/list-users.md) | read | Retrieves users from Bonusly. |
| [Me](actions/me.md) | read | Retrieves the authenticated user from Bonusly. |
| [Retrieve User](actions/retrieve-user.md) | read | Retrieves a user from Bonusly. |
| [Search Users](actions/search-users.md) | read | Finds users in Bonusly by search term. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Bonusly. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Bonusly. |
| [Remove Webhook](actions/remove-webhook.md) | delete | Deletes an existing webhook from Bonusly. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Bonusly. |

