# FTP: Native API Reference

A consolidated summary of FTP's API configuration and 1 documented operations, with links to official documentation.

- **Official docs:** https://www.npmjs.com/package/ftp

## Authentication

### FTP Auth

https://docs.google.com/document/d/141-r2bwEFg0Tr-ORFrIUPRbbGcxe2KfXqs6kcYZuevY/edit?tab=t.0

### Credentials

- **Host:** `host` · required
- **Port:** `port` · optional
- **Username:** `username` · optional
- **Password:** `password` · optional
- **Passive:** `passive` · optional
- **Secure:** `secure` · optional
- **Reject Unauthorized:** `rejectUnauthorized` · optional
- **Use SFTP:** `useSftp` · optional
- **Private Key:** `privateKey` · optional · SSH private key to be used with SFTP connections

## Endpoints (1 documented)

| Operation | Method & path |
| --- | --- |
| [Delete File](actions/delete-file.md) | `DELETE` |
