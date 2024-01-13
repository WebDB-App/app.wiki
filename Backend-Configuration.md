Here is the config env variable used by the backend

| name | role | default |
|------|------|---------|
| RESULT_LIMIT | Maximum of query result rows | 5000 |
| API_PORT | Port listening by the App | 22071 |
| WATCHER_EXCLUDE | Disable versioning for all ("true") or specific databases ("db1,db2") | "" |
| WATCHER_LIMIT | Maximum size of database to watch changements (in octet) | 1_000_000_000 |
| PROTECTED_MODE | Restrict free user input like dump and code evaluation (recommended for public install) | false |
| ADD_HOSTS | [See Doc](https://gitlab.com/web-db/public/-/wikis/Server-Scanning) | localhost |