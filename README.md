# MongoDB Replica Set Development Environment

A simple single-file Docker Compose setup for local MongoDB development with Replica Set support and Mongo Express.

## Why This Exists

Many MongoDB Docker examples rely on initialization scripts placed in `/docker-entrypoint-initdb.d`. While this approach often works, Replica Set initialization can fail due to startup timing issues. MongoDB may not yet be ready to perform the self-check required by `rs.initiate()`, causing the container to fail or enter a restart loop.

This setup uses a Docker healthcheck to initialize the Replica Set only after MongoDB is fully ready. The healthcheck retries automatically until initialization succeeds, avoiding common race conditions without requiring custom startup scripts or additional containers.

## Features

- MongoDB running as a single-node Replica Set (`rs0`)
- Automatic Replica Set initialization using a Docker healthcheck
- Persistent database storage using Docker volumes
- Mongo Express included for database browsing
- Ports bound to localhost only for improved security
- No additional initialization scripts required
- Single-file Docker Compose configuration

## Services

### MongoDB

- Image: `mongo:latest`
- Replica Set: `rs0`
- Port: `27017`
- Data persistence: Docker volume (`mongo_data`)

### Mongo Express

- Image: `mongo-express:latest`
- Port: `8081`
- Authentication disabled for convenience in local development

## Usage

Start the environment:

```sh
docker compose up -d
```

Check service status:

```sh
docker compose ps
```

View logs:

```sh
docker compose logs -f
```

Stop the environment:

```sh
docker compose down
```

Stop the environment and remove all database data:

```sh
docker compose down -v
```

## Connection Strings

### From Other Containers

Containers running on the same Docker network should connect using the Replica Set hostname:

```text
mongodb://mongo:27017/?replicaSet=rs0
```

Example with a database name:

```text
mongodb://mongo:27017/mydb?replicaSet=rs0
```

### From the Host Machine

Because the Replica Set advertises itself as:

```text
mongo:27017
```

many MongoDB drivers cannot automatically resolve the Replica Set topology when connecting from the host machine via `localhost`.

For local development tools running on the host (such as scripts, IDE extensions, or database clients), use direct connection mode:

```text
mongodb://localhost:27017/?directConnection=true
```

Example with a database name:

```text
mongodb://localhost:27017/mydb?directConnection=true
```

### When to Use Each Connection String

| Environment                          | Connection String                                  |
| ------------------------------------ | -------------------------------------------------- |
| Docker container on the same network | `mongodb://mongo:27017/?replicaSet=rs0`            |
| Host machine                         | `mongodb://localhost:27017/?directConnection=true` |

## Mongo Express

Open Mongo Express in your browser:

```text
http://localhost:8081
```

## How Replica Set Initialization Works

MongoDB requires a running Replica Set for features such as:

- Transactions
- Change Streams
- Session support used by many ODMs and frameworks

This setup uses the following healthcheck strategy:

1. Attempt to retrieve Replica Set status using `rs.status()`.
2. If the Replica Set is not initialized, run `rs.initiate()`.
3. If initialization fails because MongoDB is not fully ready, return a failure status.
4. Docker automatically retries the healthcheck until initialization succeeds.

Once initialized, subsequent healthchecks simply verify Replica Set status.

## Important Notes

### Development Use Only

This configuration is intended for local development and testing.

It is **not suitable for production environments**.

### Replica Set Hostname

The Replica Set is configured with:

```javascript
{
  _id: "rs0",
  members: [
    {
      _id: 0,
      host: "mongo:27017"
    }
  ]
}
```

If you change the MongoDB service name or hostname, you must update the Replica Set configuration accordingly.

### Existing Volumes

MongoDB stores Replica Set metadata in the data volume.

If you modify the Replica Set configuration after initialization, remove the existing volume before restarting:

```sh
docker compose down -v
```

Otherwise MongoDB may continue using the previous Replica Set configuration.

### Mongo Express Security

Mongo Express authentication is disabled:

```yaml
ME_CONFIG_BASICAUTH: "false"
```

Do not expose this setup to untrusted networks.

### localhost Binding

Ports are bound to localhost only:

```yaml
127.0.0.1:27017:27017
127.0.0.1:8081:8081
```

This prevents access from other machines on the network while allowing normal local development.

## Requirements

- Docker Engine 24 or newer
- Docker Compose v2

## License

Use freely for local development and testing.
