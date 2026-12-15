# UPGRADE

## Before an upgrade

1. Read [docs/CHANGELOG.md](../CHANGELOG.md) and the compatibility table in
   [docs/INSTALL.md](INSTALL.md#compatibility-matrix).
2. Confirm the target Keycloak version is in the table. A version outside the
   table is unverified, not "probably fine".
3. Take a database backup and copy `secret.key` and `recovery-code.key`.
4. Unpack the bundle and check it:

   ```bash
   sha256sum -c SHA256SUMS
   ```

   `MANIFEST.json` lists every file with its hash.

Release v0.1.0 is signed. Verify `SHA256SUMS.sig` with `release-key.asc` and
check the archive checksums with `sha256sum -c SHA256SUMS` before unpacking
(see [README.md](../README.md#release-assets)). After unpacking, check the inner
`SHA256SUMS` again.

## Order of a release

The schema is additive, so an older binary keeps serving while the new one is
rolled out. Apply the migration once on one node before the new binary starts.

1. Stop the old poller on the node that holds the lease, or let the release
   handle it: the new binary takes the lease with a new epoch.
2. Apply the migrations on one node only. In the two-node form both nodes keep
   `KC2T_DB_MIGRATE_ON_START=false` in normal operation, so on the chosen node
   edit `/etc/kc2t/kc2t.env` temporarily:

   ```ini
   KC2T_DB_MIGRATE_ON_START=true
   ```

   Restart `kc2t` there and wait for the log line `database migrations applied`.
   Then set the flag back to `false` and restart the same node.

3. Install the new binary on the first node, restart, and wait for `/readyz`.
4. Repeat on the second node. The second node starts with
   `KC2T_DB_MIGRATE_ON_START=false`; the schema is already at the new version.
5. Install the provider JAR on each Keycloak node, run `kc.sh build` and restart
   Keycloak one node at a time.
6. Reconcile the realm manually in the Keycloak console or Admin API: check the
   `kc2t-spi` execution config, `kc2t-cabinet` redirect URIs, realm-wide
   `browserFlow=kc2t browser`, the `kc2t.forgot.url` realm attribute, and the
   `kc2t-admin` client in every realm in `KC2T_ALLOWED_REALMS`. Check the login
   page.

For a single-node systemd service, step 2 edits `/etc/kc2t/kc2t.env` on the same
node. On every node keep `KC2T_DB_MIGRATE_ON_START=false` after the one-shot
migration.

## Schema versions

| Schema | Migration | Content |
| --- | --- | --- |
| 1 | `00001` | `kc2t_meta` |
| 2 | `00002` | challenges, chats, password-reset links, deliveries, audit |
| 3 | `00003` | recovery batches and codes |
| 4 | `00004` | chat timezone |
| 5 | `00005` | leases and epoch |

The binary does not refuse to serve on an old schema. When the schema is behind
the required version 5, it logs `database schema is behind the binary` with both
versions. Apply the migration during the release; an older schema leaves new
features without their tables.

## Keycloak upgrade and provider changes

1. Stop one Keycloak node.
2. Replace the distribution, keep `providers/kc2t-provider.jar`, and run
   `bin/kc.sh build`.
3. Start the node, wait for the admin API, and check the login page.
4. Repeat on the second node.

The theme carries its own copies of `login.ftl`, `template.ftl` and
`theme-resources.ftl`. A Keycloak minor upgrade can change the base templates.
Compare the copies with the new base, update them, and rebuild the JAR with
`make provider KEYCLOAK_PRIMARY_VERSION=<new>`. The matrix in
[docs/KEYCLOAK.md](KEYCLOAK.md#version-matrix) is the check that the copies still
render.

The provider JAR is independent of the installation domain. Changing the public
domain updates `KC2T_PUBLIC_URL` on the service and the realm attribute
`kc2t.forgot.url` in every realm; it does not require rebuilding the JAR or
running `kc.sh build`.

## Rollback

```bash
install -m 0755 /opt/kc2t/kc2t.prev /opt/kc2t/kc2t
systemctl restart kc2t
curl -fsS http://127.0.0.1:8081/readyz
```

Keep the previous binary as `/opt/kc2t/kc2t.prev` whenever a new binary is
installed. A rollback of the binary does not roll back the schema; the schema is
additive on purpose. Do not run down-migrations during a rollback.

Rolling back the provider JAR is the same: restore the previous JAR, run
`kc.sh build`, restart Keycloak. Keep the previous JAR next to the bundle.

## After the upgrade

- Log in once with a real account and approve the message in Telegram.
- Open the cabinet in the Mini App.
- Run a password reset for a test account and a recovery-code login.
- Check `audit` for errors in the first hour and confirm the schema version in
  the service log.
