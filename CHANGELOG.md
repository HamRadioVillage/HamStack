# Changelog

All notable public HamStack releases are recorded here.

HamStack uses semantic versioning while the public interface is still evolving. During
the `0.x` line, role variables and implementation boundaries may change between minor
releases when needed to establish a durable public contract.

## [Unreleased]

### Security

- `packet/winlink`: the Pat package is downloaded into the root-owned HamStack
  package cache and verified against per-architecture SHA-256 digests instead of
  being installed from an unverified file in `/tmp`.
- `services/cloudlog`: `application/config` (database credentials) is no longer
  made world-readable on every run.
- `digital/multimon-ng`: the managed decoder service runs as a dedicated
  unprivileged account under a sandboxed systemd unit instead of root.
- `digital/selfie_station`: the service runs as the dedicated `hamstack-selfie`
  account under a sandboxed systemd unit with a root-owned install tree instead
  of the Ansible automation account.
- Download verification: JS8Call AppImages ship with upstream digests and are
  verified by default; GridTracker2, Graywolf, CHIRP (wheel), NetLogger, and
  LinBPQ accept `sha256:` checksums, and all download URLs must use HTTPS.
  GridTracker2 caches packages by upstream filename so version changes are
  honored.
- `network/openwrt`: Wi-Fi, radio, route, and firewall-zone identifiers are
  validated before being rendered into the UCI script executed on the router.
- `network/routeros`: `hamstack_routeros_api_validate_certs` now defaults to
  `true`; `playbooks/network.yml` no longer inherits `become`.
- `infrastructure/technitium-dns`: the admin password must be at least 12
  characters.
- `voice/allstar` and `voice/wpsd`: credential-bearing files no longer leave
  Ansible backup copies by default (`hamstack_wpsd_config_backups`), and WPSD
  pass-through settings are written with `no_log`.

### Changed

- `services/conham-display`: the local copy now comes from the upstream CONHAM
  git repository instead of a full `wget` crawl of conham.radio. Each refresh
  runs `git ls-remote` and fetches only when the upstream commit changes. The
  refresh interval is now `hamstack_conham_refresh_interval` (default `1d`)
  and the local Caddyfile reproduces upstream's clean URLs and aliases
  (`hamstack_conham_aliases`). `hamstack_conham_source_mode`,
  `hamstack_conham_source_url`, `hamstack_conham_event_path`, and
  `hamstack_conham_refresh_minutes` are removed.

### Fixed

- Site variables moved from `group_vars/all.yml` to `group_vars/all/main.yml` in the
  example inventory, configurator, and docs. Ansible loads only the `group_vars/all/`
  directory when both exist, so the old file (callsign, grid, timezone, and other
  site values) was silently ignored. Existing local inventories must move the file:
  `mv inventory/local/group_vars/all.yml inventory/local/group_vars/all/main.yml`.
  `site.yml`, `bootstrap.yml`, and `network.yml` now fail fast while the old file
  is present next to `group_vars/all/`.
- `digital/ft8web`: added the missing nginx template that prevented the role
  from deploying.
- `scripts/qa.py` now fails when a role task references a template or file the
  role does not ship.
- Repository CI now passes `yamllint` and `ansible-lint`: a list-indentation
  error in `roles/common/defaults/main.yml` is fixed, tasks that set
  `become_user` declare `become` explicitly, and `.ansible-lint` downgrades the
  `var-naming[no-role-prefix]` and `yaml[line-length]` rules to warnings
  because the `hamstack_*` variable namespace is intentional.

## [0.1.0] - 2026-09-28

Initial public alpha release.

### Added

- Composable Ansible role families for digital modes, packet/APRS/BBS, voice/hotspot
  appliances, visual tools, shared services, desktops, infrastructure, and network
  integrations.
- Local inventory model with Ansible Vault support and shared hardware-resource
  definitions.
- Interactive configurator plus non-interactive inventory/bootstrap helpers.
- Deployment profiles for a HamCube/service node, conference control station, and
  contributor workstation.
- Packet stack support including Graywolf, APRS, LinBPQ, Pat/Winlink, and an IP-access
  ENiGMA BBS deployment.
- Digital/operator support including FLDIGI, FLRIG, WSJT-X, JS8Call, FT8Web, SSTV,
  CHIRP, NetLogger, UniPager, and multimon-ng.
- Appliance configuration for preinstalled AllStarLink ASL3 and WPSD systems.
- Shared/event services including Gatus, DCDash, Blur Deck, CONHAM display mirroring,
  Meshtastic Web, Cloudlog, Wavelog, GPS-backed time, OpenHamClock, and OpenWebRX.
- Network/infrastructure roles for 44Net Connect, Technitium DNS, basic iPXE content,
  read-only AREDN integration, OpenWrt/GL.iNet, and RouterOS.
- Offline repository QA, variable-reference generation, contributor guidance, security
  guidance, architecture documentation, and agent/maintainer instructions.

### Release expectations

- v0.1.0 is an alpha-quality public release, not a certification of every supported
  radio, interface, router, or appliance combination.
- Representative HRV hardware and deployment paths have been exercised; site-specific
  radio/audio calibration, device mapping, and application preferences may still need
  operator adjustment.
- Transmit-capable paths use conservative defaults and require the deploying operator
  to validate RF, PTT, audio, licensing, and local operating requirements.
