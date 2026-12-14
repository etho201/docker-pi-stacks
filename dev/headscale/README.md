# Headscale

Minimal cheat sheet for the `headscale` CLI. The server runs in the `headscale`
container, so every command is run through `docker exec`.

> **Note:** These are the pre-0.30 CLI commands. The `latest` image's 0.30+
> release redesigns the CLI (e.g. `headscale nodes delete 12` instead of
> `-i 12`), so upgrade the commands along with the image.

## Nodes

List all registered nodes:

```bash
docker exec -it headscale headscale nodes list
```

Find a specific node by name/hostname:

```bash
docker exec -it headscale headscale nodes list | grep -i 'node-name'
```

Grab the **ID** from the first column, then delete that node:

```bash
docker exec -it headscale headscale nodes delete -i <ID> --force
```

Confirm `<ID>` is the intended entry before running this; a wrong ID removes
the wrong node. The node must then re-register to rejoin.

## Users

```bash
docker exec -it headscale headscale users list
docker exec -it headscale headscale users create <username>
```

## Pre-auth keys

Create a reusable key (24h) for a user, then list keys:

```bash
docker exec -it headscale headscale preauthkeys create -u <username> --reusable --expiration 24h
docker exec -it headscale headscale preauthkeys list
```

## Policy (ACL)

The ACL lives at `dev/headscale/acl.hujson` and is mounted read-only into the
container. After editing it on the host, reload:

```bash
docker exec -it headscale headscale policy set -f /etc/headscale/acl.hujson
```

## Service

```bash
docker exec -it headscale headscale health
docker compose -f dev/headscale/compose.yml restart headscale
```
