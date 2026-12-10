## ADDED Requirements

### Requirement: Rename and delete speak the server's protocol
pfdk SHALL rename and delete with SFTP commands on `sftp://` and with FTP commands on `ftp://` and `ftps://`.

#### Scenario: database push over SFTP
- **WHEN** a database is pushed to an `sftp://` remote that holds a live database
- **THEN** the upload replaces it and no temporary file remains
