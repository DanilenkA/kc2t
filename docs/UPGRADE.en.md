# UPGRADE

[Русский](UPGRADE.md) | English

## Before an upgrade

1. Read [docs/CHANGELOG.md](../CHANGELOG.en.md) and the supported versions table in [docs/INSTALL.md](INSTALL.en.md#supported-keycloak-versions).
2. Confirm the target Keycloak version is in the table. A version outside the table is outside the supported set.
3. Take a database backup and copy `secret.key` and `recovery-code.key`.
4. Unpack the bundle and check it:

   ```bash
   sha256sum -c SHA256SUMS
   ```

   `MANIFEST.json` lists every file with its hash.

Release v0.2.0 is signed. Verify `SHA256SUMS.sig` with `release-key.asc` and check the archive checksums with `sha256sum -c SHA256SUMS` before unpacking (see [README.md](../README.en.md#release-assets)). After unpacking, check the inner `SHA256SUMS` again.

Version 0.2.0 brings schema version 6; migration `00006` is additive and adds the `email_messages` table. The `KC2T_SMTP_*` variables are optional: without `KC2T_SMTP_ADDR` the service runs as before. If you use your own systemd unit, add `AmbientCapabilities=CAP_NET_BIND_SERVICE` and `CapabilityBoundingSet=CAP_NET_BIND_SERVICE` to its `[Service]` section so the unprivileged `kc2t` user can listen on port 25; the shipped unit already contains both lines.

## Order of a release

The schema is additive, so an older binary keeps serving while the new one is rolled out. Apply the migration once on one node before the new binary starts.

1. Stop the old poller on the node that holds the lease, or let the release handle it: the new binary takes the lease with a new epoch.
2. Apply the migrations on one node only. In the two-node form both nodes keep `KC2T_DB_MIGRATE_ON_START=false` in normal operation, so on the chosen node edit `/etc/kc2t/kc2t.env` temporarily:

   ```ini
   KC2T_DB_MIGRATE_ON_START=true
   ```

   Restart `kc2t` there and wait for the log line `database migrations applied`. Then set the flag back to `false` and restart the same node.

3. Install the new binary on the first node, restart, and wait for `/readyz`.
4. Repeat on the second node. The second node starts with `KC2T_DB_MIGRATE_ON_START=false`; the schema is already at the new version.
5. Install the provider JAR on each Keycloak node, run `kc.sh build` and restart Keycloak one node at a time.
6. Reconcile the realm manually in the Keycloak console or Admin API: check the `kc2t-spi` execution config, `kc2t-cabinet` redirect URIs, realm-wide `browserFlow=kc2t browser`, the `kc2t.forgot.url` realm attribute, and the `kc2t-admin` client in every realm in `KC2T_ALLOWED_REALMS`. Check the login page.

For a single-node systemd service, step 2 edits `/etc/kc2t/kc2t.env` on the same node. On every node keep `KC2T_DB_MIGRATE_ON_START=false` after the one-shot migration.

## Schema versions

| Schema | Migration | Content |
| --- | --- | --- |
| 1 | `00001` | `kc2t_meta` |
| 2 | `00002` | challenges, chats, password-reset links, deliveries, audit |
| 3 | `00003` | recovery batches and codes |
| 4 | `00004` | chat timezone |
| 5 | `00005` | leases and epoch |
| 6 | `00006` | `email_messages` |

The binary does not refuse to serve on an old schema. When the schema is behind the required version 6, it logs `database schema is behind the binary` with both versions. Apply the migration during the release; an older schema leaves new features without their tables.

## Keycloak upgrade and provider changes

1. Stop one Keycloak node.
2. Replace the distribution, install `kc2t-provider.jar` from the release bundle that supports the target version to `providers/kc2t-provider.jar`, and run `bin/kc.sh build`.
3. Start the node, wait for the admin API, and check the login page.
4. Repeat on the second node.

The theme carries its own copies of `login.ftl`, `template.ftl` and `theme-resources.ftl`. A Keycloak minor upgrade can change the base templates. When upgrading Keycloak, install `kc2t-provider.jar` from the release bundle that supports the target version, and check the supported versions table in [docs/INSTALL.md](INSTALL.en.md#supported-keycloak-versions). The `bin/kc.sh build` step, restarting one node at a time and checking the login page stay the same.

The provider JAR is independent of the installation domain. Changing the public domain updates `KC2T_PUBLIC_URL` on the service and the realm attribute `kc2t.forgot.url` in every realm; it does not require rebuilding the JAR or running `kc.sh build`.

## Rollback

```bash
install -m 0755 /opt/kc2t/kc2t.prev /opt/kc2t/kc2t
systemctl restart kc2t
curl -fsS http://127.0.0.1:8081/readyz
```

Keep the previous binary as `/opt/kc2t/kc2t.prev` whenever a new binary is installed. A rollback of the binary does not roll back the schema; the schema is additive on purpose. Do not run down-migrations during a rollback.

Rolling back the provider JAR is the same: restore the previous JAR, run `kc.sh build`, restart Keycloak. Keep the previous JAR next to the bundle.

## After the upgrade

- Log in once with a real account and approve the message in Telegram.
- Open the cabinet in the Mini App.
- Run a password reset for a real account and a recovery-code login.
- Check `audit` for errors in the first hour and confirm the schema version in the service log.
- When the SMTP gateway is enabled (`KC2T_SMTP_ADDR` is set), send a message from the equipment SMTP client to an activated UPN and confirm that one Telegram message arrives and a `sent` row appears in `email_messages`.
