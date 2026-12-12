# Gateway security and compatibility

Fabric Commander Gateway 2.2.6 is a Linux-hosted Gateway and Project Worker release for x86_64 Debian/Ubuntu VMs and Unraid. This repository distributes binary-only platform kits, not the Commander source tree or native desktop clients.

## Release verification

The Gateway Update Center accepts a release only through the RSA-SHA256 signed catalog and its pinned public key. The catalog binds version, source commit/tree, Gateway and Project Worker OCI digests, and each platform kit's immutable URL, byte size, and SHA-256. The installer verifies the kit and embedded release identity before staging. Keep these checks enabled. A valid checksum alone does not replace catalog-signature or source-identity verification.

The 2.1.19 release was built from source commit `d6ba42010be0cf511db9c16070cb18a9cc302ed5` and tree `895da6d0f3dc72906fba78ede367818c3941c446`. Its two platform kits passed package verification and recursive binary/secret audit. Isolated clone update, Gateway/WebUI health, and automatic rollback passed. The published beta catalog is signed with the pinned release key.

## Platform and client boundaries

The supported Gateway kits are Linux VM and Unraid. Windows, macOS, ARM64 hosts, and Linux desktop client installation are not included in this Gateway release. The Gateway source supports separate signed Linux client release channels, but no native client binaries are distributed here. Linux client migration and updates follow their own release process. Do not infer client compatibility from Gateway health alone.

The Gateway updater creates a pre-update backup and retains the previous known-good image for recovery. Updates require owner confirmation through the Update Center; there is no automatic public-channel installation. Never place secrets or customer data in this public repository or its release assets.


## Gateway 2.2.1

These instructions also apply to Gateway 2.2.1 on supported Linux VM and Unraid hosts. The optional MCP client remains disabled by default; leave the existing signature and backup checks enabled.

## Gateway 2.2.2 security and compatibility

Gateway 2.2.2 is an x86_64 Linux VM and Unraid Gateway + Project Worker
package. The optional NOC & Control upstream OAuth integration requires
separate owner activation, explicit consent, PKCE S256 and suitable scope.
It remains OFF by default and does not grant Control access by installation.
Frozen binary-only Gateway kits retain explicit original SHA-256 and OCI
identities, while the update manifest requires the existing RSA-SHA256
signed catalog with its pinned public key. Installed QA recovery and PROD
acceptance must be proven separately from successful source/audit tests.


## Gateway 2.2.4

Gateway 2.2.4 is for x86_64 Unraid and supported Linux VM hosts. The signed catalog is RSA-SHA256 verified with the existing pinned Gateway key. New MCP providers, OAuth scopes and approved tool schemas remain opt-in, with provider permissions and identity checks enforced separately.

## Gateway 2.2.5 security and compatibility

Gateway 2.2.5 supports x86_64 Debian/Ubuntu Linux VM and Unraid installation kits, with the Gateway and Project Worker tied to one source SHA. Pinned RSA-SHA256 catalog signatures and source/package SHA-256 integrity remain mandatory. The optional universal MCP client uses explicit owner consent, TLS hostname checks and authorized IP pinning against DNS rebinding. Native desktop clients are not part of this public Gateway release.

## Gateway 2.2.6 authorization and binary identity

The optional provider-neutral MCP integration uses explicit human consent and OAuth PKCE S256. Permissions derive from verified provider/resource discovery, but activation requires an actual token grant, current provider tool list and the site's own access control. `inventory:read` alone must not authorize monitoring; monitoring tools are read-only and existing safeguards reject mutating scopes and untrusted schemas. The release preserves the registered RSA-SHA256 public update signature and SHA-256 digests, without introducing a new signing identity or any dependency on native client upgrades. Publishing a release never installs it on PROD automatically.

## Gateway 2.2.8 RSA bridge and compatibility

Gateway **2.2.8** keeps the existing pinned RSA-SHA256 v2 catalog verification compatible with installations on supported x86_64 Linux VMs and Unraid. The reviewed source commit is `851e57674a68201f5aa507522cb15f1e3907d6df`. The signing candidate binds the original trusted OCI digests, immutable platform-manifest checksum, two package SHA-256 values and a separately signed six-check isolated QA receipt. This prevents mixing older QA evidence with a newer build.

Future Sigstore/Cosign OIDC verification remains preparatory and is not an active trust fallback in this release. Gateway MCP OAuth rights for NOC and Lexit Apps still require individual user consent, explicit scopes, verified provider metadata and site ACL. Native Windows/macOS/Linux desktop client releases are separately signed and not contained in the Gateway packages. Always preserve rollback data and confirm live health; publishing is not a PROD update.

## Gateway 2.2.9 authorization, update and compatibility

Gateway **2.2.9** keeps the existing pinned RSA-SHA256 v2 catalog verification compatible with installations on supported x86_64 Linux VMs and Unraid. The reviewed source commit is `5fdbdb2f3148d4bfee326b4f64f1e228ddd3ed55`. The signing candidate binds the original trusted OCI digests, the immutable platform-manifest checksum, two package SHA-256 values and a separately signed six-check isolated QA receipt, so older QA evidence cannot be mixed with a newer build.

Outbound MCP OAuth connections keep their access-token expiry in the encrypted store and use the previously approved refresh token instead of reusing an expired token; scope, issuer and resource checks and token revocation are unchanged. The refresh is covered by tests, without a live provider session. The new MCP policy lets operators allow or deny tools per client; tool schema changes are held until approved again. No new signing identity is introduced, and OAuth rights, customer ACLs and tool approvals are not widened automatically. Native Windows/macOS/Linux desktop client releases are separately signed and not contained in the Gateway packages. Always preserve rollback data and confirm live health; publishing is not a production update.

## Gateway 2.2.10 authorization, update and compatibility

Gateway **2.2.10** keeps the existing pinned RSA-SHA256 v2 catalog verification compatible with installations on supported x86_64 Linux VMs and Unraid. The reviewed source commit is `fe102ba6e61eaf6eebb5cc6c4449726e7bcf6be8`. The signing candidate binds the original trusted OCI digests, the immutable platform-manifest checksum, two package SHA-256 values and a separately signed six-check isolated QA receipt, so older QA evidence cannot be mixed with a newer build; the process start of the Project Worker was verified by hand on the QA host.

The MCP console and the Server tab are a preview and do not widen access: OAuth rights, customer ACLs and tool approvals are not extended automatically. `MC_WEB_TRUSTED_PROXIES` accepts CIDR networks (too wide networks are ignored and logged once). The rollback of a relay-state restore no longer needs a shared file system, and copies are removed only after `fsync`. No new signing identity is introduced. Native Windows/macOS/Linux desktop client releases are separately signed and not contained in the Gateway packages. Always preserve rollback data and confirm live health; publishing is not a production update.

## Gateway 2.2.11 security and compatibility

Gateway **2.2.11** preserves the pinned RSA-SHA256 v2 update catalog contract on x86_64 Debian/Ubuntu Linux VMs and Unraid. Release source `1749e9b1ef4b08c7aaea8f67b9f46dfb3dcd6dbb`, matching immutable Gateway/Worker OCI digests, independently checked original kits and a freshly signed real 7/7 isolated QA receipt bind the reviewed release. Only the catalog has an RSA-SHA256 release signature; the binary kits and manifest are verified through the signed catalog and their SHA-256 identities.

The optional, owner-internal Hermes OAuth client-scope exception is default-off. Only the exact separately approved private SHA256 client fingerprint may enable it at the root `/mcp` endpoint; it does not open customer access, bypass existing upstream policy or modify legacy clients. Native desktop clients remain on separate channels. A public release does not install or activate anything on PROD, and rollback must retain a tested known-good version.

## Gateway 2.2.12 security and compatibility

The performance hotfix keeps live registration, policy, and schema-pin checks for tool execution. Cached discovery is scoped by authenticated client and session. The existing pinned RSA-SHA256 catalog signature, binary-only asset integrity and rollback contract remain unchanged. No new state migration or permissions are introduced by this release.

## Gateway 2.2.13 security and compatibility

Explicit HTTPS callbacks are opt-in and matched exactly; existing OAuth and PKCE checks remain active. The pinned RSA-SHA256 catalog verification and live upstream authorization and schema checks are unchanged.

## Gateway 2.2.14 security and compatibility

Unknown values in stored firewall rules never widen access: an allow rule with an unknown source kind, action or tool class grants nothing, a deny rule or an unknown action refuses. OAuth redirect addresses managed by the owner require the owner session and CSRF protection and follow the rules of `MC_OAUTH_HTTPS_REDIRECT_URIS`. The watchdog no longer restarts a task automatically until its process is confirmed ended. The pinned RSA-SHA256 catalog verification is unchanged; the new state files are additive and ignored by 2.2.13.

## Gateway 2.2.15 security and compatibility

While the OAuth store is locked or damaged, the outgoing sign-in is rejected; it never falls back to a static token. The appearance choice is kept only in the browser and adds no permission. The pinned RSA-SHA256 catalog verification is unchanged, and 2.2.15 changes no stored format.

## Gateway 2.2.16 security and compatibility

The call log keeps metadata only, never arguments or results. New for each call are the duration, the response size and a stable error code. The log holds up to 14,000 allowed calls and 6,000 refusals for at most 30 days. A held upstream tool stays blocked: every call still checks its schema against the pin. The console shows a NOC scope as "bereits gewährt" (already granted) only for a confirmed sign-in. The pinned RSA-SHA256 catalog verification is unchanged. Going back to 2.2.15 is tested; it drops, at the next cleanup, every log entry beyond 2,000 allowed calls and 1,000 refusals (up to 17,000 entries with a full log). Going back to older versions is not tested and not recommended.

## Gateway 2.2.17 security and compatibility

The hint on covered rules is computed in the browser from the saved rule list; it adds no permission and changes no decision of the gateway. The rule editor and the colour scheme change no API, no rule format and no stored data. The rule export is a single read of the existing policy interface in one consistent read; it changes no rule. The file holds a fixed list of fields and no credentials or tokens; a client source appears only as a fingerprint (a global rule has `*`). Comments and alias names are exported only with the tick set at the click, in plain text as entered. The pinned RSA-SHA256 catalog verification is unchanged. Going back to 2.2.16 is tested by a downgrade probe from 2.2.17 to 2.2.16 (47 steps, no failure); going back to older versions is not tested and not recommended.

## Gateway 2.2.18 security and compatibility

A rule set that cannot be read leads to a refusal, not to a pass. The pinned RSA-SHA256 catalog verification is unchanged. Rolling back to 2.2.17 is tested with the downgrade probe. Going back to older versions is not tested and not recommended.

## Gateway 2.2.19 security and compatibility

The gateway refuses HEAD requests to sign-in callbacks. The pinned RSA-SHA256 catalog verification is unchanged. Rolling back to 2.2.18 is tested with the downgrade probe. Going back to older versions is not tested and not recommended.

## Gateway 2.2.20 Sigstore catalog signature

From 2.2.20 the beta catalog is signed with Sigstore by the signing workflow of the source repository, without an RSA signature; the bundle `latest.json.sigstore.json` takes the place of `latest.json.sig`. A gateway checks it with the cosign and TrustedRoot pinned in its kit and the workflow identity of the kit's Sigstore policy. A gateway that has accepted a Sigstore catalog once accepts only Sigstore catalogs afterwards. A gateway without a ready verifier (kit 2.2.15 or older, or cosign and TrustedRoot missing) gets no 2.2.20 update. Source identity, kit SHA-256 values and recovery checks stay binding.

## Gateway 2.2.21 security and compatibility

The file tools refuse, with the text "protected path", the paths of the secret mounts, of the LLM provider keys and, on Linux, of `/proc/self`; processes started through `start_process` can read `/proc/self/environ` while they run in the same container and as the same user, and under macOS the check is not measured. The audit log and the session journal replace Google keys, Groq keys and registered secrets; an unregistered key without a known prefix is not recognized. The Sigstore catalog signature, source identity, SHA-256 values and recovery checks stay binding.
