# <img src="https://images.mindcloud.co/apps/icons/pantry_1778173076845.png" alt="Pantry logo" width="28" height="28"> Pantry: Universal API

Store and manage JSON baskets with Pantry

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pantry/latest
- **Category:** IT Operations / Database
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getpantry.cloud
- **Vendor API docs:** https://documenter.getpostman.com/view/3281832/SzmZeMLC

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Pantry Details](actions/get-pantry-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pantry/actions/get-pantry-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Basket

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Replace Basket](actions/create-or-replace-basket.md) | create | Creates or replaces a basket in Pantry. |
| [Delete Basket](actions/delete-basket.md) | delete | Deletes an existing basket from Pantry. |
| [Get Basket Contents](actions/get-basket-contents.md) | read | Retrieves basket contents from Pantry. |
| [Update Basket Contents](actions/update-basket-contents.md) | update | Updates basket contents in Pantry. |

### Pantry

| Action | Operation | Description |
| --- | --- | --- |
| [Get Pantry Details](actions/get-pantry-details.md) | read | Retrieves pantry details from Pantry. |
| [Update Pantry Details](actions/update-pantry-details.md) | update | Updates pantry details in Pantry. |

### Public Basket

| Action | Operation | Description |
| --- | --- | --- |
| [Get Public Basket Contents](actions/get-public-basket-contents.md) | read | Retrieves public basket contents from Pantry. |
| [Get Public Basket ID](actions/get-public-basket-id.md) | read | Retrieves a public basket ID from Pantry. |

