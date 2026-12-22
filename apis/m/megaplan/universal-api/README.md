# <img src="https://images.mindcloud.co/apps/icons/megaplan-icon_1776867119470.png" alt="Megaplan logo" width="28" height="28"> Megaplan: Universal API

Megaplan API v3 integration for CRM, tasks, employees, documents, offers, invoices, projects, and related account resources.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/megaplan/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 60
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://megaplan.ru
- **Vendor API docs:** https://m60888876.megaplan.ru/api/v3/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/megaplan/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (60)

### Account Info

| Action | Operation | Description |
| --- | --- | --- |
| [List Account Info](actions/get-account-info.md) | read |  |

### Consignment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Consignment](actions/g-et-consignment-id89c79c96.md) | read |  |
| [List Consignment](actions/g-et-consignment8475e2fc.md) | read |  |
| [Create Consignment](actions/p-ost-consignment-ide28969a6.md) | create |  |

### Contractor Company

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Contractor Company](actions/d-elete-contractor-company-idf1fb1f9b.md) | delete |  |
| [Get Contractor Company](actions/g-et-contractor-company-idd2a96eab.md) | read |  |
| [List Contractor Company](actions/g-et-contractor-company9e68924f.md) | read |  |
| [Create Contractor Company](actions/p-ost-contractor-company-idf0ed4ae2.md) | create |  |
| [Create Contractor Company](actions/p-ost-contractor-company6a39dd15.md) | create |  |

### Contractor Human

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Contractor Human](actions/d-elete-contractor-human-idc1874191.md) | delete |  |
| [Get Contractor Human](actions/g-et-contractor-human-id161a9507.md) | read |  |
| [List Contractor Human](actions/g-et-contractor-human1cb34131.md) | read |  |
| [Create Contractor Human](actions/p-ost-contractor-human-id6294d755.md) | create |  |
| [Create Contractor Human](actions/p-ost-contractor-human44f33981.md) | create |  |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Deal](actions/d-elete-deal-id25a61849.md) | delete |  |
| [Get Deal](actions/g-et-deal-ida67919a2.md) | read |  |
| [List Deal](actions/g-et-deal502406fe.md) | read |  |
| [Create Deal](actions/p-ost-deal-id44864281.md) | create |  |
| [Create Deal](actions/p-ost-dealff9859b3.md) | create |  |

### Doc

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Doc](actions/d-elete-doc-ideef30a90.md) | delete |  |
| [Get Doc](actions/g-et-doc-id824f6a06.md) | read |  |
| [List Doc](actions/g-et-doc34f3e930.md) | read |  |
| [Create Doc](actions/p-ost-doc-id2e5679b3.md) | create |  |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Employee](actions/d-elete-employee-id64ffa678.md) | delete |  |
| [Get Employee](actions/g-et-employee-id16d0319b.md) | read |  |
| [List Employee](actions/list-employees.md) | read |  |
| [Create Employee](actions/p-ost-employee-id714ff83f.md) | create |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Invoice](actions/d-elete-invoice-ide74e1ad6.md) | delete |  |
| [Get Invoice](actions/g-et-invoice-id8e70400e.md) | read |  |
| [List Invoice](actions/g-et-invoice1d8b0201.md) | read |  |
| [Create Invoice](actions/p-ost-invoice-id53d8209e.md) | create |  |
| [Create Invoice](actions/p-ost-invoice842da1cb.md) | create |  |

### Offer

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Offer](actions/d-elete-offer-id540925e9.md) | delete |  |
| [Get Offer](actions/g-et-offer-id39ddcb56.md) | read |  |
| [List Offer](actions/g-et-offer10016cf4.md) | read |  |
| [Create Offer](actions/p-ost-offer-idb50e0bb9.md) | create |  |
| [Create Offer](actions/p-ost-offerd5088682.md) | create |  |

### Payer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payer](actions/g-et-payer-iddd531ac2.md) | read |  |
| [List Payer](actions/g-et-payer5c29f374.md) | read |  |
| [Create Payer](actions/p-ost-payer-id3411f266.md) | create |  |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Project](actions/d-elete-project-id8631b37c.md) | delete |  |
| [Get Project](actions/g-et-project-id73f4bff9.md) | read |  |
| [List Project](actions/g-et-project0d814dd1.md) | read |  |
| [Create Project](actions/p-ost-project-id1e6817f1.md) | create |  |
| [Create Project](actions/p-ost-projectd3d8267d.md) | create |  |

### Search

| Action | Operation | Description |
| --- | --- | --- |
| [List Search](actions/g-et-doc-search3c62370c.md) | read |  |
| [List Search](actions/g-et-employee-search359d76fa.md) | read |  |

### Task

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Task](actions/d-elete-task-id775df228.md) | delete |  |
| [Get Task](actions/g-et-task-id018e080a.md) | read |  |
| [List Task](actions/g-et-task756a2c73.md) | read |  |
| [Create Task](actions/p-ost-task-id5a20d930.md) | create |  |
| [Create Task](actions/p-ost-task601fca78.md) | create |  |

### Todo

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Todo](actions/d-elete-todo-id2ad282d1.md) | delete |  |
| [Get Todo](actions/g-et-todo-id43c4df78.md) | read |  |
| [List Todo](actions/g-et-todoaefb15e4.md) | read |  |
| [Create Todo](actions/p-ost-todo-id9c49f41d.md) | create |  |
| [Create Todo](actions/p-ost-todoec4f080e.md) | create |  |

### Warehouse

| Action | Operation | Description |
| --- | --- | --- |
| [Get Warehouse](actions/g-et-warehouse-id4c772427.md) | read |  |
| [List Warehouse](actions/g-et-warehouse30b14284.md) | read |  |
| [Create Warehouse](actions/p-ost-warehouse-id7a0bbd4c.md) | create |  |

