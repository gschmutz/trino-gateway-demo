# platys-platform - List of Services

| Service | Links | External<br>Port | Internal<br>Port | Description
|--------------|------|------|------|------------
|[markdown-viewer](./documentation/services/markdown-viewer )|[Web UI](http://127.0.0.1:80)|80<br>|3000<br>|Platys Platform homepage viewer
|[postgresql](./documentation/services/postgresql )||5432<br>|5432<br>|Open-Source object-relational database system
|[trino-1](./documentation/services/trino )|[Web UI](http://127.0.0.1:28082/ui/preview)|28082<br>28087<br>|8080<br>8443<br>|SQL Virtualization Engine
|[trino-2](./documentation/services/trino )|[Web UI](http://127.0.0.1:28083/ui/preview)|28083<br>28088<br>|8080<br>8443<br>|SQL Virtualization Engine
|[trino-cli](./documentation/services/trino )||||Trino CLI
|[trino-gateway](./documentation/services/trino-gateway )|[Web UI](http://127.0.0.1:28270) - [Rest API](http://127.0.0.1:28270/entity/GATEWAY_BACKEND)|28270<br>|8080<br>|Trino Gateway
|[trino-worker-11](./documentation/services/trino )||||SQL Virtualization Engine
|[trino-worker-21](./documentation/services/trino )||||SQL Virtualization Engine|

**Note:** init container ("init: true") are not shown