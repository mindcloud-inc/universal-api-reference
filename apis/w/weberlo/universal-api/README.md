# <img src="https://images.mindcloud.co/apps/icons/idq-s-gvv-q-logos_1775149562791.jpeg" alt="Weberlo logo" width="28" height="28"> Weberlo: Universal API

Track attribution, analyze campaigns, and measure marketing performance

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/weberlo/latest
- **Category:** Marketing
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://weberlo.com/
- **Vendor API docs:** https://developers.weberlo.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Websites](actions/list-websites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weberlo/actions/list-websites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (17)

### Ad Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ad Channel](actions/create-ad-channel.md) | create | Creates an ad channel in Weberlo. |
| [Delete Ad Channel](actions/delete-ad-channel.md) | delete | Deletes an ad channel from Weberlo. |
| [Get Ad Channel](actions/get-ad-channel.md) | read | Retrieves an ad channel from Weberlo. |
| [Update Ad Channel](actions/update-ad-channel.md) | update | Updates an ad channel in Weberlo. |

### Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Channel](actions/create-channel.md) | create | Creates a new channel in Weberlo. |
| [Delete Channel](actions/delete-channel.md) | delete | Deletes an existing channel from Weberlo. |
| [List Channels](actions/list-channels.md) | read | Retrieves a list of channels from Weberlo. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Form Submit Event](actions/create-form-submit-event.md) | create | Creates a form submit event in Weberlo. |
| [Create Transaction Event](actions/create-transaction-event.md) | create | Creates a transaction event in Weberlo. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [List Persons](actions/list-persons.md) | read | Retrieves a list of persons from Weberlo. |
| [List Visitors](actions/list-visitors.md) | read | Retrieves a list of visitors from Weberlo. |
| [Search Pages](actions/search-pages.md) | read | Finds pages in Weberlo by search query. |

### Utm Channel

| Action | Operation | Description |
| --- | --- | --- |
| [Create UTM Channel](actions/create-utm-channel.md) | create | Creates a UTM channel in Weberlo. |
| [Delete UTM Channel](actions/delete-utm-channel.md) | delete | Deletes a UTM channel from Weberlo. |
| [Get UTM Channel](actions/get-utm-channel.md) | read | Retrieves a UTM channel from Weberlo. |
| [Update UTM Channel](actions/update-utm-channel.md) | update | Updates a UTM channel in Weberlo. |

### Website

| Action | Operation | Description |
| --- | --- | --- |
| [List Websites](actions/list-websites.md) | read | Retrieves a list of websites from Weberlo. |

