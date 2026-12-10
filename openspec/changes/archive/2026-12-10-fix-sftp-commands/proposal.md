## Why
Over `sftp://` pfdk sent the FTP commands `RNFR`/`RNTO`, `DELE` and `RMD`. curl rejects them ("Unknown SFTP command"), so `db:push`, `db:migrate`, `db:init` and `remote:rm` could not finish: the upload stayed under its temporary name.

## What Changes
- On `sftp://` use curl's SFTP commands `rename`, `rm` and `rmdir` with quoted absolute paths (`~/` stays relative to the home folder).
- FTP and FTPS are unchanged.
