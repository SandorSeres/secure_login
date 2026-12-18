# Secure Login app gateway

## Routing contract

The historical domain separation is retained:

- `https://ai.code.hu` — Secure Login authentication and user accounts.
- `https://research.code.hu/` — the **root application of the shared host**,
  currently AI-Dashboard.
- `https://research.code.hu/apps/<app-id>/` — further applications mounted
  under a prefix on that shared host.
- `https://<a name of its own>` — an application that cannot be mounted under a
  prefix. Its hostname is its own Caddy site, and it is that site's root.
- Caddy routes to explicitly registered Docker service targets and calls Secure
  Login to enforce the existing N:M grant **before each request**.

The shared host needs **one DNS record**, not one per application; an
application that takes a hostname of its own adds exactly one record of its
own. The current `ai.code.hu` Caddy site, existing login logic and the
`127.0.0.1:8380` host-only AI-Dashboard port remain unchanged.

The registry, not the layout, is the description the gateway and the API both
read: a row's `public_url` decides which site an application belongs to and
whether its mount prefix is empty or `/apps/<app-id>`.

## Current CAG registration

The CAG instance is registered as `cag` and is assigned to the `sseres` user:

| Field | Value |
| --- | --- |
| Public URL | `https://cag.code.hu` |
| Upstream | `http://cag-cag-api-1:8080` |
| Docker network | `cag_default` |

CAG uses root-absolute `/knowledge` and `/ask/stream` URLs, so it must use its
own hostname rather than `research.code.hu/apps/cag`. The generated Caddy site
is `app-cag.code.hu.caddy`, and Caddy joins `cag_default` through
`compose.app-gateway.yaml`.

After signing in to Secure Login, open
`https://ai.code.hu/applications/cag/launch`. Without an application cookie,
`https://cag.code.hu/` correctly returns `401`. The CAG API itself is
unauthenticated, so its direct port must not be treated as the public entry
point.

## Admin menu

The additive `application_targets` table stores only
`application_id`, `public_url`, `upstream_origin`, and `docker_network`.
The existing `users`, `applications` and `user_application_access`
records are not rewritten.

In `bash admin.sh`:

- **4** registers a new application (with URL and network).
- **8** updates an existing application's URL and network **without deleting
  users or grants**.
- **5** grants an application to an existing user.
- **6** revokes an application grant.

For the existing `ai-dashboard`, use menu **8**:

```text
Alkalmazásazonosító: ai-dashboard
Nyilvános URL: https://research.code.hu
Belső cél-URL: http://ai-dashboard-secure-app-dashboard-1:8000
Docker-hálózat: ai-dashboard-secure-app_dashboard-control
```

The *host* port `8380` is preserved and is **not** the port used
by Caddy inside Docker. Caddy reaches the AI-Dashboard's container port
`8000` via the named Docker network.

For another app, e.g. `korrupcio-kutatas`, the external address must be:

```text
https://research.code.hu/apps/korrupcio-kutatas
```

### What a prefixed application must do

Only one application may own the host root, so everything else lives under
`/apps/<app-id>/`. That prefix is the application's mount point and it belongs
to that application alone: no route on this host maps a root-level path into an
`/apps/` application, because another application's `/api/...` must never be
read as the root portal's.

The route therefore strips the prefix before the upstream, so the application
sees its own root and its internal routes work unmodified. The consequence is
on the page the application sends: any URL written into it without the prefix
is a request for someone else's namespace, and the gateway cannot honestly
serve it. So a prefixed application must emit `/apps/<app-id>/...` in every
link, asset, API call and WebSocket URL it generates.

Frameworks that build those URLs from a configured base path support this
directly. An application that cannot be told its own mount point cannot be
mounted under a prefix; give it a hostname of its own (its own DNS record and a
Caddy site) rather than a prefix, and register that address in menu **8**.
`docs/OPENWEBUI.md` is that migration worked through end to end.

On its own hostname an application is that site's root, so nothing is stripped
or added and its root-absolute URLs are correct as they are. The hostname has
to resolve to this machine before it is registered, because Caddy gets a
certificate per hostname. The address is stored lowercase with no path, port or
query: a site *is* an application root. Two applications may not name the same
hostname, and a hostname may not host both a root and a prefix.

Every site becomes its own generated file in `caddy/app-gateway-generated/`,
always named `app-<hostname>.caddy`. A file named exactly `<hostname>.caddy`
would be a Caddyfile placeholder source, so that name is never used.

The bare `/apps/<app-id>` is rewritten to the slash form inside the authorized
route instead of redirected, because a redirect would leave the route before
the browser holds an application cookie and land on `401` with no way back.

Only one app may own a given host root. A second root registration on the same
hostname is rejected by the catalog's unique constraint and gateway validation;
two root applications are fine as long as they name different hostnames, which
is exactly how a dedicated host joins the layout.

## Why the root portal matters

AI-Dashboard uses root-relative paths `/api`, `/static`, `/assets`
and `/ws`. Routing it at `research.code.hu/` preserves those paths
without changing AI-Dashboard code. Other apps may run under
`/apps/<app-id>/` if their frontend/API supports the path prefix or
the Caddy prefix stripping. Apps that use absolute `/api`, `/static`
or `/ws` **cannot be assumed to work** beneath a subpath without
app-specific testing.

The Caddy generator explicitly rejects unknown `/apps/*` paths rather than
falling back to the root portal.

## Secure Login integration

From an authenticated Secure Login session at `ai.code.hu`:

```text
https://ai.code.hu/applications/ai-dashboard/launch
```

The launch endpoint verifies the current N:M grant, then issues a
60-second single-use Redis ticket and redirects to the registered
`research.code.hu` redemption endpoint. Caddy redeems the ticket
through the Secure Login API and creates a Secure, HttpOnly, signed
cookie scoped by application identifier. Every subsequent request
requires this cookie and rechecks the N:M grant.

A revoked grant denies access on subsequent HTTP requests.
This also covers the root portal's APIs and static content.

An issued cookie carries an identifier and the id of the Secure Login
session that minted it. Both are server-side records, so a cookie can
never outlive the login that produced it: when that session is ended by
logout, a password change or an administrative action, or simply
expires, the cookie stops working even if somebody copied it. Logout
ends only the session that clicked it, so a second device stays
signed in; a password change or a level change ends every session of
that user.

Logging out of `ai.code.hu` cannot delete a cookie that lives on the
shared application hostname, so the revocation works from the records
the gateway wrote when it issued them. Revoking the application grant
remains the way to block one app for one user.

Native WebSocket connections that are already established still need a
reconnect (or connection-level revocation) before a change takes effect.

For security, the generated Caddy site removes the gateway cookie
before proxying to an upstream. Do not route applications requiring
their *own* Cookie header through this configuration without separate
integration work.

## Session storage

Every key is namespaced under `secure-login:` in Redis (`REDIS_URL`);
password-reset tokens use `reset:`. Losing Redis logs users out of the
applications, which is the intended fail-closed behavior.

    secure-login:session:<username>:<jti>        the login itself
    secure-login:session-owner:<scope_id>        "<username>:<jti>" owning it
    secure-login:app-scope:<scope_id>            a live login's binding record
    secure-login:app-cookie:<scope>:<app>:<id>   a cookie the gateway issued
    secure-login:app-cookie-revoked:<id>         denied cookie identifiers
    secure-login:app-ticket:<sha256>             a 60-second launch ticket

A `scope_id` is the handle of one login. It travels only inside the
short-lived ticket, which this service writes and only this service
reads: neither a cookie nor a header can carry it, because Caddy strips
cookies before reaching an application host and an upstream must never
learn a revocation handle. A ticket whose scope has no live record
issues an `unscoped` cookie, restable only by a revocation that ends
everything.

## Which application a request belongs to

`X-Gateway-App` names the application in both `authorize` and the
upstream request. A client must not get to choose it, and the value is
set with `request_header` *before* `forward_auth`: Caddy builds the
authorization subrequest from the incoming headers, so a value set only
inside the block would leave a client-sent one in place.

`redeem` is reached at the application host and no `forward_auth` has
run by then, so it has no header to trust. It resolves the application
from the `Host` and path the proxy actually routed, matched against the
configured public addresses. A header that disagrees with that address
resolves to nothing, so neither a client nor one application's backend
can have this host mint another application's cookie.

Its route passes the `/apps/<app-id>` prefix through rather than stripping
it, because the prefix is the address that names the application. The API
mounts redeem at `/_secure-login/redeem` for a root application and at
`/apps/{app_id}/_secure-login/redeem` for a prefixed one; the two forms
resolve to different applications and must stay registered side by side. An
application on a hostname of its own uses the first form on its own host, so
its site carries exactly one redeem block and no `/apps/*` namespace.

Comparison with the registry is case-folded on both sides: `Host` is lowered,
and the hostname of a configured `public_url` is lowered too, because a
hostname is case-insensitive while a Caddy site block is not. A row naming a
userinfo, port, path fragment or query never matches a `Host` value.

## WebSocket and browser writes

`forward_auth` copies the client's `Upgrade` and `Connection` headers into
its own subrequest. Secure Login serves no WebSocket, so uvicorn would
answer an upgraded subrequest with `403` and every handshake would fail
authorization. The block therefore sends `header_up -Upgrade` and
`header_up -Connection`: the authorize call is always an ordinary HTTP
request, while the real request is still proxied upgraded. The origin
check keeps working because `X-Original-Upgrade` carries what the client
asked for, and a WebSocket handshake or a `POST`/`PUT`/`PATCH`/`DELETE`
must originate on the application's own origin.

## Deployment and safeguards

The CLI only writes generated Caddy configuration and a Docker
Compose network overlay. It does **not** touch running containers.

Before activating on the Spark:
1. Back up Secure Login PostgreSQL data and configuration.
2. Check external DNS and HTTPS for `research.code.hu`, and for every
   dedicated application hostname before it is registered.
3. Validate generated Caddy and Compose configuration.
4. Verify that Caddy can join the existing AI-Dashboard Docker network.
5. Recreate **only** the Secure Login API and Caddy with the generated overlay.
6. Test an assigned user, an unassigned user, revocation and app API paths.

No changes to AI-Dashboard images or application data are needed.
Do **not** use `docker compose down -v`.

Do not merge or deploy this PR without successful CI plus
Spark acceptance verification.
