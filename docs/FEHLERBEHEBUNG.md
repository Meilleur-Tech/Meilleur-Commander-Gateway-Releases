# Gateway troubleshooting

This guide covers the Linux VM and Unraid Gateway kits, including Gateway 2.2.6 and earlier supported releases. Use only steps that match the platform and release actually installed.

## Release is not offered

Keep the Update Center open for up to five minutes while its signed catalog refreshes. Confirm that the installed Gateway has the Update Center and that its configured channel is the intended signed channel. A version is not installable if the catalog signature, channel, package size, SHA-256, release identity, platform, or version check fails. Do not edit the catalog cache or disable signature verification. If 2.2.6 is not listed after its public release is announced, retain the displayed error and operation ID for the administrator.

## Download or checksum failure

Re-download the matching platform kit and run `sha256sum -c SHA256SUMS` from the directory containing the official release checksum file. A mismatch, missing asset, or wrong platform means the file must not be installed. Network downloads that continue to make progress may take time; do not launch a second installation while the first operation is active.

## Gateway does not become healthy

Read the Update Center operation status and host recovery-plane status. The updater checks health and release identity and attempts automatic rollback if the candidate cannot activate. After rollback, confirm the previous version and health before retrying. Do not remove the previous image or pre-update backup while the operation is unresolved.

## Still blocked

Record the Gateway version, platform, operation ID, and sanitized error text. Exclude credentials, `.env` contents, access tokens, private keys, and full logs from public reports. Contact the administrator with that limited evidence.


## Gateway 2.2.1

These instructions also apply to Gateway 2.2.1 on supported Linux VM and Unraid hosts. The optional MCP client remains disabled by default; leave the existing signature and backup checks enabled.

## Gateway 2.2.2 troubleshooting

If Gateway 2.2.2 is publicly announced but the signed Update Center still
shows version 2.2.1, allow the normal catalog refresh and inspect the
actual channel, signature-validation and transport error before retrying.
Never edit channel data, disable signatures or manually overwrite the
running Docker image. An optional NOC OAuth Login button being unavailable
can mean the Control MCP issuer or inventory scope is not yet ready.
Retain the pre-update backup and the prior known-good recovery image.


## Gateway 2.2.4

For Gateway 2.2.4, an unavailable or mismatched release signature, unknown SHA-256, expired catalog, missing Project Worker or failed MCP/Web health check is a HOLD. Keep the previous known-good version and use official recovery instead of overriding integrity checks.

## Gateway 2.2.5 troubleshooting

If 2.2.5 is not offered, verify the public signed catalog, installation identity and status refresh before retrying. The cached previous check is not the running version. On installation or health failure, inspect the recovery operation identifier and verify rollback to the known-good image. Do not bypass the catalog signature, SHA-256 integrity check or retry an operation whose outcome is unknown.

## Gateway 2.2.6 MCP monitoring authorization

If `find_clients`, `get_client_details` or `get_ap_link_diagnostics` is not authorized, inspect the actual provider-granted token scopes, active connection state, live discovered tool schemas and permitted site/building ACL. For `monitor:read`, reconnect with explicit browser OAuth/PKCE consent; never edit token scopes or manually create a tool. Missing collection coverage and stale device samples are not proof of an RF fault. The independent native client release channel is unaffected.

## Gateway 2.2.8 operator troubleshooting

If **2.2.8** is announced but no valid update appears, verify the distribution's signed RSA-SHA256 `latest.json`, the release tag, installed platform, expected kit SHA256 and the Update Center's actual catalog status. The source repository or GitHub CI displaying 2.2.8 does not make an installable signed release.

During an interrupted update, inspect the operation ID and its real phase, running container identity, previous known-good image, backup and health. If failure follows Docker cutover, require `failed/rollback_succeeded` with a healthy previous container before retrying. For an in-flight restart the same authenticated operation should progress to `completed`; never edit stored operation JSON or bypass a missing QA gate. Capture sanitized log evidence without credentials.

## Gateway 2.2.9 operator troubleshooting

If **2.2.9** is announced but no valid update appears, verify the distribution's signed RSA-SHA256 `latest.json`, the release tag, installed platform, expected kit SHA256 and the Update Center's actual catalog status. A displayed version number alone does not make an installable signed release.

If `upstream_*` tools fail with `upstream_policy_unavailable`, the MCP policy store is missing while its marker exists: restore it from the backup, or set `MC_UPSTREAM_POLICY_RECREATE=1` once (an empty policy with the default `deny`, with a warning at every start while the variable is set). If an update is refused with `downgrade_not_allowed`, the target is older than the installed version. If a provider connection asks for a new sign-in after the update, the stored refresh authorization was missing or revoked; reconnect with explicit consent. Never edit stored operation files or bypass a missing QA gate; capture sanitized log evidence without credentials.

## Gateway 2.2.10 operator troubleshooting

If **2.2.10** is announced but no valid update appears, verify the distribution's signed RSA-SHA256 `latest.json`, the release tag, installed platform, expected kit SHA256 and the Update Center's actual catalog status. A displayed version number alone does not make an installable signed release.

If the MCP console shows the rule set but cannot save it, the policy of this image is read-only; the console then only displays it. If a rollback to 2.2.9 shows a 426 error on the pairing page behind a TLS proxy, `MC_WEB_TRUSTED_PROXIES` still contains a CIDR network, which 2.2.9 does not understand: replace it by single addresses first. Never edit stored operation files or bypass a missing QA gate, and capture sanitized log evidence without credentials.

## Gateway 2.2.11 operator troubleshooting

If Gateway **2.2.11** is not offered, check the installed platform, the beta update channel, the RSA-SHA256 signature of `latest.json`, the immutable `v2.2.11` GitHub release assets and the matching [SHA-256 inventory](SHA256SUMS-2.2.11.txt). A release tag, version label or healthy QA container alone cannot authorize an installation.

On failed update, follow the Recovery Plane operation status and verify the restored known-good image and backup. Before a downgrade to 2.2.9, change CIDR-form `MC_WEB_TRUSTED_PROXIES` values back to individual addresses as documented in the [2.2.11 notes](RELEASE-NOTES-2.2.11.md). Keep all secrets, OAuth client fingerprints, token values, private keys and customer data out of support reports.

## Gateway 2.2.12 troubleshooting

The upstream timing log reports connection, discovery and dispatch duration. The catalog cache and compact responses are opt-in. If the update is not offered, verify the signed catalog and immutable release; do not install an unverified kit. The remaining cross-instance cache eviction limitation is described in the [2.2.12 notes](RELEASE-NOTES-2.2.12.md).

## Gateway 2.2.13 troubleshooting

For Control OAuth callback errors, check the exact HTTPS URL in the operator-configured allowlist, and retain PKCE. For upstream tools, copy the exact namespace from the catalog and omit guessed tenant/target. On an ambiguous operation outcome, stop and reconcile before retrying.

## Gateway 2.2.14 troubleshooting

A firewall rule with an unknown source kind, action or tool class is shown as "Unbekannte Regel" in the console: as an allow rule it grants nothing, as a deny rule or with an unknown action it refuses. Delete or replace such a rule. After a cleanup from another chat a process status reports `removed` instead of `unknown_process`. If the update is not offered, verify the signed catalog and the immutable release assets of 2.2.14.

## Gateway 2.2.15 troubleshooting

An OAuth sign-in endpoint that answers 503 with `store_locked` reports a temporary lock: retry after the `Retry-After` of 5 seconds. `store_corrupt` and `store_unreadable` do not pass by themselves: check the file or restore it from the backup. After a start with a locked or damaged store a new sign-in through the gateway needs a restart (for a damaged store only after the file is repaired or restored). A `start` of a process tool that answers `process_journal_busy` has sent nothing; repeat it. An owner guard run ends at once with `ok: false` when its process reports `removed`, `orphaned` or `target_restarted`. If the update is not offered, verify the signed catalog and the immutable release assets of 2.2.15.

## Gateway 2.2.16 troubleshooting

In the individual view ("Einzeln") of the traffic tab the console shows the newest 100 calls; 500 entries are available only while the view is paused, and paging in the console follows in a later release. Full-text search and "is not" filters for client and server exist only in the API; the console has no field for them yet. Changing a filter while the view is paused keeps it paused. If pausing fails, the error message stays visible until the next click clears it. An upstream tool whose schema changed is held and named in the connection's tool catalog; the other tools of the connection keep working. A tool that stays held after a synchronization remains blocked but is not listed as held. If a connection is deactivated exactly while its tools are being imported after a sign-in, it can become active again: check it after the sign-in. If the update is not offered, verify the signed catalog and the immutable release assets of 2.2.16.

## Gateway 2.2.17 troubleshooting

A rule marked "wird von Regel #N verdeckt, greift nie" is fully covered by an earlier active rule: the first matching active rule decides, and a deny has no precedence over an allow. The mark changes no rule and no decision; to make the rule work, move it above rule #N or switch rule #N off. A deny covered by an allow shows a warning, because it does not block the calls the allow already lets through. A deny covered by another deny is shown neutrally: it still acts on the upstream management of its source. Some covered rules are not recognized: only what can be proven safely is marked. In the rule editor the server and tool fields are lists of the known connections, with an entry for free input. A value of an existing rule that no connection knows is shown as "(nicht bekannt)" and stays unchanged when you save. The colour scheme "Blau" exists only in the new interface (UI3), not in the Classic view; the choice is kept in the browser only. The export of the rule set contains the saved state only, never an unsaved draft; the status line says so. Comments and alias names are in the file only if the tick "Kommentare und Aliasnamen einschließen (Klartext)" was set at the click; the tick is off by default and off again after every export, reload and tab change. A file exported with the tick contains those texts as typed; treat it like the rule set itself. If the update is not offered, verify the signed catalog and the immutable release assets of 2.2.17.

## Gateway 2.2.18 troubleshooting

If the gateway refuses a call because the rule set could not be read, check the rule store and try again. The retention cleanup skips sessions that are pinned when it checks them: pin a session before the cleanup, and pin it again if it was changed at the same time. The button behind an "allowed by rule #N" row opens the rule; the number is its position in the saved rule set, and with unsaved changes the editor can number it differently. If the update is not offered, verify the signed catalog and the immutable release assets of 2.2.18.

## Gateway 2.2.19 troubleshooting

A HEAD request to a sign-in callback is refused; use GET. If the update is not offered, verify the signed catalog and the immutable release assets of 2.2.19.

## Gateway 2.2.20 troubleshooting

If the Update Center reports "Katalog nicht erreichbar oder Signatur ungültig" once 2.2.20 is published, the gateway may have no ready Sigstore verifier: its kit is 2.2.15 or older, cosign or the TrustedRoot is missing, or cosign cannot start on the host (for example a mount with `noexec`). Install a kit from 2.2.16 or later first, then update. If "Sperren …" in the traffic view offers no quick block, its preview names the reason, for example "Bereits abgelehnt durch Regel #N" or a request to reload the rules.

## Gateway 2.2.21 troubleshooting

If the rule editor, the quick block or the aliases do not save and name saved group definitions, the rule set is managed through groups, and the answer names the reason. If a file tool answers "protected path", the path is one of the protected paths of the gateway. If the update is not offered, verify the signed catalog and the immutable release assets of 2.2.21.
