# <img src="https://images.mindcloud.co/apps/icons/mx-toolbox_1776088834427.png" alt="Mx Toolbox logo" width="28" height="28"> Mx Toolbox: Universal API

Check DNS, MX, and email delivery health with MxToolbox

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mxToolbox/latest
- **Category:** Communication / Email Communications
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mxtoolbox.com/
- **Vendor API docs:** https://knowledgebase.mxtoolbox.com/home/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Blocklist](actions/check-blocklist.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mxToolbox/actions/check-blocklist/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "target": "string"
  }
}'
```

## Actions (20)

### A Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup A Record](actions/lookup-a-record.md) | read |  |

### Aaaa Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup AAAA Record](actions/lookup-aaaa-record.md) | read |  |

### Asn Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup ASN Information](actions/lookup-asn-information.md) | read |  |

### Bimi Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup BIMI Record](actions/lookup-bimi-record.md) | read |  |

### Blocklist Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Check Blocklist](actions/check-blocklist.md) | read |  |

### Cname Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup CNAME Record](actions/lookup-cname-record.md) | read |  |

### Dkim Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup DKIM Record](actions/lookup-dkim-record.md) | read |  |

### Dmarc Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup DMARC Record](actions/lookup-dmarc-record.md) | read |  |

### Dns Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Check DNS Servers](actions/check-dns-servers.md) | read |  |

### Http Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup HTTP](actions/lookup-http.md) | read |  |

### Https Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup HTTPS](actions/lookup-https.md) | read |  |

### Mta-sts Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup MTA-STS Record](actions/lookup-mta-sts-record.md) | read |  |

### Mx Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup MX Records](actions/lookup-mx-records.md) | read |  |

### Ptr Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup PTR Record](actions/lookup-ptr-record.md) | read |  |

### Smtp Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Test SMTP](actions/test-smtp.md) | read |  |

### Soa Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup SOA Record](actions/lookup-soa-record.md) | read |  |

### Spf Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup SPF Record](actions/lookup-spf-record.md) | read |  |

### Tcp Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup TCP Port](actions/lookup-tcp-port.md) | read |  |

### Txt Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup TXT Record](actions/lookup-txt-record.md) | read |  |

### Whois Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup WHOIS](actions/lookup-whois.md) | read |  |

