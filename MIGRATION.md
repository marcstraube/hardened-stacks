# Migration Guide

Manual steps required when updating to a new major version of this repository. The regular update procedure
is described in the [README](README.md#updates) and in each stack's README.

## 2.x → 3.0

### authentik 2026.11 (breaking)

authentik moves from the 2026.8 to the 2026.11 release line.

**Upgrade path.** authentik must be upgraded one release line at a time, always to the latest patch version
of each line. Update to **2026.8.7** first, start it and check that it works, then update to **2026.11.0**.
Downgrades are not possible, so dump the database before each step:

```sh
docker exec authentik-postgres pg_dump -U authentik -d authentik -Fc > authentik-$(date +%Y%m%d-%H%M).dump
```

**Base URL is required.** authentik no longer starts without a base URL. Before upgrading, open the Admin
interface of 2026.8.7, go to **System** > **Settings** and check that **Base URL** is set. Then add the same
URL to the stack's `.env`; `docker compose` refuses to start the stack without it:

```sh
AUTHENTIK_URL=https://authentik.example.com
```

It is passed to server and worker as `AUTHENTIK_WEB__BASE_URL`. If the setting is still empty during the
upgrade, authentik fills it from this variable.

**Review before upgrading.** The following changes only matter if the feature is in use:

- The **Read-only** role gains access to the Admin interface. Check which users and groups have this role.
- Property mappings for sources, OAuth2 scopes and the SCIM, RAC, Google Workspace and Microsoft Entra ID
  providers must return a dictionary or `None`.
- SAML sources verify the assertion audience; SAML providers with a verification certificate require signed
  logout messages.
- Expressions that call `user.set_password()` now raise an error.
- Multi-tenancy is removed: the upgrade aborts if additional tenants exist.
- RAC endpoints are migrated to devices; open RAC sessions are terminated.

**After upgrading.** The upgrade rebuilds the event indexes and blocks writes to the events table while it
runs. Once the stack is healthy, update the query planner statistics:

```sh
docker exec authentik-postgres psql -U authentik -d authentik -c 'ANALYZE;'
```

Outposts must run the same version as the server: update external outposts (proxy, LDAP, RAC) at the same
time. The embedded outpost is updated with the server.

See the [authentik 2026.11 release notes](https://docs.goauthentik.io/releases/2026.11) for all changes.
