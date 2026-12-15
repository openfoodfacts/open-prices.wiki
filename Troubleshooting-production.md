What to do when https://prices.openfoodfacts.org (or its API) is down or very slow.

- [TL;DR: the API is down](#tldr-the-api-is-down)
- [How it's deployed](#how-its-deployed)
- [Diagnose](#diagnose)
- [Mitigate](#mitigate)
- [Where else to look](#where-else-to-look)

## TL;DR: the API is down

On the server (see [How it's deployed](#how-its-deployed)), in this order:

**1. Is it the gunicorn workers?** If the frontend answers but the API hangs, the workers are stuck (the most common case).

```bash
curl -s -o /dev/null -w "frontend %{http_code} %{time_total}s\n" -m 10 localhost:8190/
curl -s -o /dev/null -w "api      %{http_code} %{time_total}s\n" -m 10 localhost:8190/api/v1/status
```

If both hang: nginx or the whole VM is the problem, see [Container status](#container-status) and [Host resources](#host-resources).

**2. Save the evidence** (a restart erases it):

```bash
docker exec open_prices-postgres-1 psql -U <user> -d <db> -c "select pid, now()-query_start as dur, state, wait_event_type, left(query,200) from pg_stat_activity where state<>'idle' order by dur desc limit 15;" > ~/incident-$(date +%F-%H%M)-db.txt
docker logs --since 15m open_prices-nginx-1 > ~/incident-$(date +%F-%H%M)-nginx.log 2>&1
docker logs --since 15m open_prices-api-1 > ~/incident-$(date +%F-%H%M)-api.log 2>&1
```

(`<user>` and `<db>`: `POSTGRES_USER` and `POSTGRES_DB` in `~/open-prices-org/.env`)

**3. Restart the API:**

```bash
docker restart open_prices-api-1
```

Then investigate from the saved files, with the commands below.

## How it's deployed

- Production: VM `scaleway-docker-prod-2` (`10.13.1.201`, on `scaleway-03`), user `off`, in `~/open-prices-org` (deployed by `.github/workflows/container-deploy.yml`)
- Request path: `scaleway-proxy` (nginx, TLS) → app nginx (`open_prices-nginx-1`, port `8190`) → gunicorn (`open_prices-api-1`, **4 workers, 30s timeout**) → Postgres (`open_prices-postgres-1`, `mem_limit: 4g`)
- Other containers: `open_prices-scheduler-1` (Django Q tasks: OCR, ML, imports), `open_prices-update-listener-1` (OFF product updates from Redis)
- The app nginx also serves the frontend (static files): that's why the frontend can work while the API is down

### Container names vs service names

Docker Compose names containers `<project>-<service>-<index>`: service `api` → container `open_prices-api-1`.

```bash
docker logs open_prices-api-1        # container name: works from anywhere
docker compose logs api              # service name: only from ~/open-prices-org (needs docker-compose.yml + .env)
```

This page uses container names.

## Diagnose

### Container status

```bash
docker ps -a --filter name=open_prices --format 'table {{.Names}}\t{{.Status}}\t{{.RunningFor}}'
docker inspect open_prices-api-1 --format 'OOMKilled={{.State.OOMKilled}} restarts={{.RestartCount}} started={{.State.StartedAt}} image={{.Config.Image}}'
```

- `Restarting` or `Exited (137)`: the container is crashing / was killed
- `OOMKilled=true`: real out of memory (only Postgres has a memory limit)
- `started` / `image`: check if the problem started with a deploy

### gunicorn logs (api)

```bash
docker logs --since 1h --tail 300 open_prices-api-1
docker logs --since 6h open_prices-api-1 2>&1 | grep -c "WORKER TIMEOUT"                     # how many
docker logs --since 24h open_prices-api-1 2>&1 | grep "WORKER TIMEOUT" | cut -c2-14 | uniq -c  # per hour: when did it start?
```

How to read them:

- `WORKER TIMEOUT (pid:…)` followed by `Worker (pid:…) was sent SIGKILL! Perhaps out of memory?`: a request took **more than 30s**, so the gunicorn master killed the worker. Despite the message, it's **not** an out of memory (gunicorn prints "Perhaps out of memory?" for every SIGKILL). Check `OOMKilled` (above) to be sure.
- With only 4 workers, a few slow requests at the same time block everything else: the API looks down.
- `Enqueued [DjangORM] …`: normal, tasks sent to the scheduler.

### nginx logs (status codes)

```bash
docker logs --since 2h open_prices-nginx-1 2>&1 | awk -F'"' '{print $3}' | awk '{print $1}' | sort | uniq -c | sort -rn
```

- **499**: the client gave up before getting an answer (mobile apps / browsers give up before 30s)
- **502**: gunicorn killed the worker (timeout) or is not reachable
- **504**: nginx waited 90s (`proxy_read_timeout`) without answer: the request was queued, waiting for a free worker
- Lines like `,`, `is`, `failed`: nginx error log lines, mixed in the output (see below)

Note: in the app nginx logs, `$remote_addr` is the Docker gateway (`172.19.0.1`). The real client IP is the `X-Forwarded-For` field (8th `"`-separated field).

### Which endpoints, which clients

```bash
# endpoints of failed requests (499/502/504), ids replaced by <id>
docker logs --since 2h open_prices-nginx-1 2>&1 | awk -F'"' '$3 ~ /^ (499|502|504) / {split($2,r," "); split(r[2],p,"?"); print r[1], p[1]}' | sed -E 's#/[0-9]+(/|$)#/<id>\1#g' | sort | uniq -c | sort -rn | head -20

# endpoints of all requests (what the load looks like)
docker logs --since 2h open_prices-nginx-1 2>&1 | awk -F'"' '{split($2,r," "); split(r[2],p,"?"); print r[1], p[1]}' | sed -E 's#/[0-9]+(/|$)#/<id>\1#g' | sort | uniq -c | sort -rn | head -20

# top User-Agents on the API (one bot dominating?)
docker logs --since 2h open_prices-nginx-1 2>&1 | grep '"GET /api/' | awk -F'"' '{print $6}' | cut -c1-90 | sort | uniq -c | sort -rn | head -15

# top real IPs on the API
docker logs --since 2h open_prices-nginx-1 2>&1 | grep '"GET /api/' | awk -F'"' '{print $8}' | sort | uniq -c | sort -rn | head -15

# requests that timed out (nginx error log)
docker logs --since 2h open_prices-nginx-1 2>&1 | grep "upstream timed out" | grep -o 'request: "[^"]*"' | cut -d'?' -f1 | sort | uniq -c | sort -rn | head
```

The nginx log format has no request duration (`$request_time`), so we can't sort by slowness: failed requests (499/502/504) are the best proxy.

Known crawlers (e.g. `meta-externalagent`) browse the frontend pages (`/app/products/…`): each page triggers several API calls.

### Postgres activity

```bash
docker exec open_prices-postgres-1 psql -U <user> -d <db> -c "select pid, now()-query_start as dur, state, wait_event_type, left(query,200) from pg_stat_activity where state<>'idle' order by dur desc limit 15;"
```

- Queries running for more than a few seconds are the likely cause of the worker timeouts: run it a few times, if the same query keeps showing up, that's the culprit
- `wait_event_type = Lock`: queries blocked by another one
- `docker exec open_prices-postgres-1 pg_isready`: is Postgres up at all

### Host resources

```bash
df -h                    # full disk? (images, postgres, docker logs)
free -h                  # memory, swap
uptime                   # load average
docker stats --no-stream # CPU / memory per container ("MEM LIMIT" = host RAM when there's no limit)
```

## Mitigate

### Restart

```bash
docker restart open_prices-api-1                      # gunicorn only (most cases)
cd ~/open-prices-org && docker compose restart        # everything
```

Save the logs first (see [TL;DR](#tldr-the-api-is-down)): restarting only buys time if the cause is still there.

### Kill a long-running query

```bash
docker exec open_prices-postgres-1 psql -U <user> -d <db> -c "select pg_terminate_backend(<pid>);"
```

(`<pid>` from the [Postgres activity](#postgres-activity) query)

### Block a bot

- By IP, on `scaleway-proxy` (needs the infra team): `fail2ban-client set nginx-manual-ban banip <IP>`
- By User-Agent: Open Prices doesn't use the `$deny_user_agents` blocklist of `scaleway-proxy` yet, see [openfoodfacts-infrastructure#762](https://github.com/openfoodfacts/openfoodfacts-infrastructure/issues/762)

### More gunicorn workers

`GUNICORN_WORKERS` in `~/open-prices-org/.env`, then `cd ~/open-prices-org && docker compose up -d api`.

- The VM is big (70 cores, 128 GB), 4 workers is low
- Check Postgres first: if the DB is the bottleneck, more workers = more load on it
- The `.env` is **regenerated at each deploy** (`GUNICORN_WORKERS=4` in `container-deploy.yml`): to keep it, change it there

## Where else to look

- `scaleway-proxy:/var/log/nginx/prices.log` (and `prices.errors.log`): access logs before the VM, with the real client IPs
- Sentry: Open Prices project (errors, tracebacks)
- Monitoring: the blackbox probe only checks `/api/v1/status` (no DB check), and the VM is not scraped yet, see [openfoodfacts-infrastructure#762](https://github.com/openfoodfacts/openfoodfacts-infrastructure/issues/762)
- Follow-up issues: [open-prices#1741](https://github.com/openfoodfacts/open-prices/issues/1741) (backend), [openfoodfacts-infrastructure#762](https://github.com/openfoodfacts/openfoodfacts-infrastructure/issues/762) (infra)
