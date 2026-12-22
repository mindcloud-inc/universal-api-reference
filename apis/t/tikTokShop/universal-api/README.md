# <img src="https://images.mindcloud.co/apps/icons/tiktok-shop-icon-logo-symbol-free-png_1770912979719.png" alt="TikTok Shop logo" width="28" height="28"> TikTok Shop: Universal API

TikTok Shop through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tikTokShop/latest
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://partner.tiktokshop.com/docv2/page/666012dd609d4402cc3be995?external_id=666012dd609d4402cc3be995

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authorized Shops](actions/get-authorized-shops.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tikTokShop/actions/get-authorized-shops/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Aftersales Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Search Aftersales Requests](actions/search-aftersales-requests.md) | read |  |

### Authorized Shops

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authorized Shops](actions/get-authorized-shops.md) | read |  |
| [Get Order Detail](actions/get-order-detail.md) | read |  |
| [Get Package Shipping Document (v2)](actions/get-package-shipping-document-v2.md) | read |  |

### Cancellations

| Action | Operation | Description |
| --- | --- | --- |
| [Search Cancellations](actions/search-cancellations.md) | read |  |

### Cash Flow Statement Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Statements](actions/get-statements.md) | read |  |
| [Get Transactions by Statement](actions/get-transactions-by-statement.md) | read |  |

### Getpackagedetail

| Action | Operation | Description |
| --- | --- | --- |
| [Get Package Detail](actions/get-package-detail.md) | read | Returns information about a package, including handover time slot, tracking number, and shipping provider information. |

### Getshippingproviders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shipping Providers](actions/get-shipping-providers.md) | read | This API is used to obtain the shipping provider corresponding to the specified delivery option. |

### Gwdo

| Action | Operation | Description |
| --- | --- | --- |
| [Get Warehouse Delivery Options](actions/get-warehouse-delivery-options.md) | read | This API is used to obtain a list of delivery options available through the seller's designated warehouse. |

### Gwh

| Action | Operation | Description |
| --- | --- | --- |
| [Get Warehouse List](actions/get-warehouse-list.md) | read | This API retrieves all warehouse information associated with the seller. Warehouse information includes name, status, address, and other… |

### Inventories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Inventory](actions/get-product-inventory.md) | read | Use this api to get product stock details. |

### Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [Update Inventory](actions/update-inventory.md) | update |  |

### Order Fulfillment

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Order](actions/cancel-order.md) | update | Use this API to cancel an order on behalf of a seller. In the US and UK markets, when an item is out of stock, partial cancellation on the… |
| [Split Orders](actions/split-orders.md) | create | Use this API to confirm an order split. Note that ​​supported split levels vary by region​​: - Some regions support ​​item-level splits​​… |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Mark Package As Shipped](actions/mark-package-as-shipped.md) | create | This API is currently exclusive to the following markets: US, UK, ES, IE. This API is for sellers who fulfill orders through their own… |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Packages](actions/create-packages.md) | create |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Get Product](actions/get-product.md) | read | Retrieve all properties of a product that is in the DRAFT, PENDING, or ACTIVATE status. |
| [Search Products](actions/search-products.md) | read |  |

### Refunds

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Refund](actions/calculate-refund.md) | read |  |

### Return Merchandise Authorizations

| Action | Operation | Description |
| --- | --- | --- |
| [Search Return Merchandise Authorizations](actions/search-return-merchandise-authorizations.md) | read |  |

### Returns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Aftersale Eligibility](actions/get-aftersale-eligibility.md) | read |  |
| [Get Available Review Decisions](actions/get-available-review-decisions.md) | read |  |
| [Get Decision Eligibility](actions/get-decision-eligibility.md) | read |  |
| [Get Reject Reasons](actions/get-reject-reasons.md) | read |  |
| [Get Return Records](actions/get-return-records.md) | read |  |
| [Search Returns](actions/search-returns.md) | read |  |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order List](actions/get-order-list.md) | read |  |

### Shippackage

| Action | Operation | Description |
| --- | --- | --- |
| [Ship Package](actions/ship-package.md) | update | Use this API to ship a package. There are two kinds of shipping options available: TikTok Shipping or Seller Shipping. - TikTok Shipping:… |

### Shipping Service

| Action | Operation | Description |
| --- | --- | --- |
| [List Eligible Shipping Service](actions/list-eligible-shipping-service.md) | read | Use this API ( for US ) to query the list of available shipping services when specifying packages' size or weight. The shipping fee and… |

### Tiktok Shipping

| Action | Operation | Description |
| --- | --- | --- |
| [Get Package Shipping Document](actions/get-package-shipping-document.md) | read | For orders shipped by TikTok Shop, this API retrieves the URL of shipping documents (shipping label and packing slip) for a package… |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactions by Order](actions/list-transactions-by-order.md) | read |  |

