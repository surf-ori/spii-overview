# Deploying SPII's backends

For the team that runs SPII's services. This guide covers what runs where, the two containers, their settings,
the security rules, how to update and how to check a deployment.

Status (17 December 2026): both containers are built and tested, but neither runs anywhere public yet. Until they
do, the pages work without them. The catalogue then shows its static copy, and the automatic checks run in the
visitor's browser.

## What runs where

| What | Where | To deploy |
|---|---|---|
| The pages: this overview, 1A–3B, the design system, the service catalogue's page, SPII's assessment app (the 1B page, also at 3B's address) | GitHub Pages, from each repository's `main` | nothing: a merge to `main` publishes |
| The weekly automatic check of every catalogue service (`assess.yml`, Mondays) | GitHub Actions in [spii-3b-toolbox-shared-tools](https://github.com/surf-ori/spii-3b-toolbox-shared-tools) | nothing |
| Adding or changing a service from an issue (`add-service.yml`), the weekly walk (`walk.yml`), minting PIDs (`mint-pid.yml`, by hand) | GitHub Actions in [eosc-services-catalog](https://github.com/surf-ori/eosc-services-catalog) | nothing, apart from the PID secrets (below) |
| **The catalogue API** | a container: [eosc-services-catalog `Dockerfile`](https://github.com/surf-ori/eosc-services-catalog/blob/main/Dockerfile) | **yes** |
| **The checks API** | a container: [spii-3b-toolbox-shared-tools `Dockerfile`](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/blob/main/Dockerfile) | **yes** |

Neither container keeps any state: there is no database and no volume. The catalogue's data are the files of
its repository, baked into the image. Both containers can be replaced at any moment.

## The two containers

| | Catalogue API | Checks API |
|---|---|---|
| Code | [`api/app/main.py`](https://github.com/surf-ori/eosc-services-catalog/blob/main/api/app/main.py) | [`checks_api/app.py`](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/blob/main/checks_api/app.py) |
| Serves | `/api/services` (harvested by the EOSC EU Node, EEN Guidelines V7.2), `/api/catalogue` (for the catalogue page), `/api/dcat`, `/api/scrape`, `/api/pid`, `/mcp`, `/.well-known/api-catalog`, `/.well-known/eosc-federation/node` | `POST /api/check {address, service}`: the report of the weekly check, for one address, on request; `GET /api/check` describes it |
| Docs | `/api/docs` | `/api/check/docs` |
| Port in the container | 8000 | 8000 |
| Health | `GET /healthz` (also the image's `HEALTHCHECK`) | `GET /healthz` (also the image's `HEALTHCHECK`) |
| Outgoing traffic | to the web pages it reads (`/api/scrape`) and to SURF's PID service (Handle REST API) when minting | to any public address it is asked to check (see Security) |
| User | non-root (uid 10001) | non-root (uid 10001) |

### One address

The pages expect both APIs under **`https://services.eosc.nl`**. That address is already in the catalogue page,
in the app and in the catalogue's `/.well-known/api-catalog`.

- `/api/check` and everything under it goes to the checks API.
- Everything else goes to the catalogue API.

To use another host name, change it in those three places too (search for `services.eosc.nl` in eosc-services-catalog
and spii-1b-principles-alignment-tool).

## Settings (environment variables)

### Catalogue API

| Variable | What | Default |
|---|---|---|
| `PID_API` | SURF's Handle REST API, e.g. `https://<handle server>:8000/api/handles/` | empty: minting off |
| `PID_PREFIX` | the prefix SURF gave, e.g. `21.12345` | empty: minting off |
| `PID_USER` | the handle admin, `index:handle`, e.g. `300:21.12345/USER01` | |
| `PID_PASSWORD` | its password | |
| `PID_MINT_TOKEN` | the token for `POST /api/services/{slug}/pid` (`Authorization: Bearer …`); long and random, e.g. `openssl rand -hex 32` | empty: the endpoint answers 503 |
| `PID_SUFFIX_PREFIX`, `PID_LANDING`, `PID_METADATA_TYPE` | see [`api/pid.py`](https://github.com/surf-ori/eosc-services-catalog/blob/main/api/pid.py) | |

The same four `PID_*` values are also repository secrets of eosc-services-catalog, for the *Mint PIDs* workflow.
A PID is permanent, so a maintainer only mints one after review.

### Checks API

| Variable | What | Default |
|---|---|---|
| `ALLOWED_ORIGINS` | the sites that may call it from a browser, comma-separated | `https://surf-ori.github.io` |
| `TRUST_PROXY` | `1`: take the client from the first address in `X-Forwarded-For`. Only behind a proxy you run that sets that header itself. | off |
| `CHECK_SECONDS` | time limit of one check | 90 |
| `CHECK_REQUESTS` | requests one check may make | 120 |
| `MAX_PARALLEL` | checks at the same time (above it: 503) | 2 |
| `PER_MINUTE` | checks per client per minute (above it: 429) | 6 |
| `CATALOGUE_URL` | the catalogue whose service descriptions it reads | its GitHub Pages site |

## Running it

### With Docker Compose (a test, or a small server)

[`deploy/`](../../deploy/) in this repository has a compose file. It holds the two APIs and a small proxy
(Caddy) that gives them one address as described above.

```sh
cd deploy
cp env.example .env        # all optional; never commit .env
docker compose up -d --build
curl localhost:8080/healthz              # the catalogue API
curl localhost:8080/api/check            # the checks API
```

The images are built straight from the repositories' `main` branches.

For production, either:

- put your own ingress (with TLS) in front of port 8080; or
- replace `:80` in [`deploy/Caddyfile`](../../deploy/Caddyfile) with the host name and publish ports 80 and 443, so
  Caddy gets and renews the certificate itself.

### With your own ingress or platform

Build or pull the two images and run them. Then route the paths with your ingress, as in this nginx example:

```nginx
location /api/check { proxy_pass http://checks:8000;    proxy_set_header X-Forwarded-For $remote_addr; }
location /          { proxy_pass http://catalogue:8000; proxy_set_header X-Forwarded-For $remote_addr; }
```

Set `TRUST_PROXY=1` on the checks API only when the ingress sets `X-Forwarded-For` itself, as above. Overwrite the
header, don't append to it. Never publish the checks API on a port of its own while `TRUST_PROXY=1`: a caller
could then choose its own address and get around the per-client limit.

Both containers are started with `--no-proxy-headers`, so uvicorn never takes the client address from a header.

## Security

- **TLS** at the ingress; the containers speak plain HTTP inside.
- **The checks API fetches addresses that others give it.** Every request it makes passes `spii_check.public`. That
  means public http(s) addresses only, also after a redirect and for every address a site names itself. It never
  connects to `file:`, localhost, private or link-local addresses (cloud metadata included), `.local` or `.internal`.
- **Block private networks for its outgoing traffic.** The name is resolved once for the check and again for the
  request, so a site that changes its DNS answer in between (DNS rebinding) could still reach an internal address.
  An egress rule on the checks API's container or network closes that gap. Block 10.0.0.0/8, 172.16.0.0/12,
  192.168.0.0/16, 127.0.0.0/8, 169.254.0.0/16, 100.64.0.0/10, ::1, fc00::/7 and fe80::/10, and any internal ranges
  of your own.
- **Limits:** per check 90 s and 120 requests; 2 checks at a time; 6 per client per minute. Raise them only with
  the capacity to match.
- **CORS:** the checks API answers browsers only from `ALLOWED_ORIGINS`, never with credentials. The catalogue API
  is public and read-only, so it allows every origin, also without credentials. The one endpoint that changes
  something (minting) needs `PID_MINT_TOKEN`.
- **Secrets** (`PID_PASSWORD`, `PID_MINT_TOKEN`) belong in the platform's secret store, never in an image or in
  `.env` under version control.
- Neither API signs anyone in or stores personal data. The logs hold the addresses that were checked and the
  callers' IP addresses; keep them as your log policy says.

## Updating

- **The pages** update themselves: a merge to `main` publishes on GitHub Pages.
- **The catalogue API** serves the files of its image. After a merge to eosc-services-catalog's `main` (a new or
  changed service, usually from the *Add service from issue* workflow), build a new image and replace the container:
  `docker compose up -d --build catalogue`. The quickest way to keep it current is a scheduled rebuild (for example
  nightly), or a webhook on pushes to `main`.
- **The checks API** changes only with spii-3b-toolbox-shared-tools' code or guidelines:
  `docker compose up -d --build checks` after a merge there.
- The repositories' test workflows build both images and test that they answer, so `main` always builds.

## Checking a deployment

```sh
H=https://services.eosc.nl
curl -fs $H/healthz                                   # {"status":"ok"}
curl -fs $H/api/services | head -c 200                # the services, for the EOSC EU Node
curl -fs $H/.well-known/api-catalog | head -c 200     # the API catalogue (SPII G1.1)
curl -fs $H/api/check                                 # the checks API and its limits
curl -s -X POST $H/api/check -H 'content-type: application/json' \
     -d '{"service":"eosc-services-catalog"}' | head -c 300               # a real check (some seconds)
curl -s -o /dev/null -w '%{http_code}\n' -X POST $H/api/check -H 'content-type: application/json' \
     -d '{"address":"http://169.254.169.254/"}'                            # 422: not a public address
curl -s -i -X OPTIONS $H/api/check -H 'Origin: https://surf-ori.github.io' \
     -H 'Access-Control-Request-Method: POST' | grep -i access-control-allow-origin
```

Then open the [assessment app](https://surf-ori.github.io/spii-1b-principles-alignment-tool/#add) and add an
infrastructure on its Interoperability step. Run the automatic checks: the status should say "by SPII 3B's checks
API". In the [catalogue](https://surf-ori.github.io/eosc-services-catalog/), the line above the services should name
the catalogue API, not "Develop mode".

### A test on your own computer

Run the compose file, serve the app locally, and open it with `?checks=http://localhost:8080/api/check`. Only
`localhost` or `127.0.0.1` is accepted there. Two things to know:

- Chrome blocks a public page, such as the app on GitHub Pages, from calling an API on localhost (Private Network
  Access). So serve the app locally too, e.g. `python3 -m http.server 8765` in a clone of the 1B repository.
- Add that page's origin to `ALLOWED_ORIGINS` in `.env`.

## What was checked, and what not

Checked:

- Both images built from `main`.
- `/healthz`, `/api/services`, `/api/catalogue`, `/api/pid`, `/.well-known/api-catalog` and the docs answered;
  Docker reported both containers healthy.
- Through the compose proxy:
  - the routing worked;
  - CORS answered only for `https://surf-ori.github.io`;
  - a private address got 422;
  - the seventh check within a minute got 429, also with a forged `X-Forwarded-For`.
- A real check of the catalogue's own address through the checks API took about 7 s. From the app it filled in 20
  answers and left none unchecked, against 15 filled in and 5 unchecked in the browser.

Not checked:

- A production host, TLS, the egress rule, and the PID settings against SURF's real PID service. Those wait for
  the hosting decision and for a SURF prefix and credentials.

## Decisions for the team that runs it

1. The host name. `services.eosc.nl` is assumed; anything else is three small changes, listed above.
2. Where the containers run, and who renews them after a merge.
3. The egress rule for the checks API.
4. The PID prefix and credentials from SURF (the plan's step E2).
