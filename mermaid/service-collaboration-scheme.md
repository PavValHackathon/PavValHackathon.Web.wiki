```mermaid
flowchart LR
    sql.Server[(Database)]
    memcache[(Memory cache)]
    web.Api[Api]

    Client <--> web.Api
    web.Api <--> sql.Server
    web.Api <--> memcache
```