# `services/conham-display`

Maintains a last-known-good local copy of `conham.radio` for conference use when
WAN connectivity is unreliable.

The role checks out the upstream CONHAM source repository
(`codeberg.org/alatartheblue/conham.radio`) and serves the static files locally
through a Caddy HTTPS container. Each refresh first runs `git ls-remote`; when
the upstream commit is unchanged it exits without fetching anything. When it has
changed, the role shallow-fetches that commit into a release directory named by
the commit hash and switches it in atomically. A failed fetch leaves the
previous local copy untouched, and the five newest releases are retained.

Upstream pages link to each other with absolute `https://conham.radio/...`
URLs. The refresh rewrites those to local paths so a kiosk never leaves the
local server. The live site's routing is reproduced in the local Caddyfile:

- `/` serves `hamstack_conham_index_page`;
- extensionless paths such as `/saintcon` serve `saintcon.html`;
- `hamstack_conham_aliases` maps short paths to pages, for example
  `dc: dc34` serves `dc34.html` at `/dc`. Upstream defines its aliases on the
  production server rather than in the repository, so update this mapping
  when upstream moves an alias (for example, to the next DEFCON page).

The default refresh interval is daily. During a conference, shorten it in
inventory and re-run the playbook:

```yaml
hamstack_conham_refresh_interval: 15min
```

To refresh immediately:

```bash
sudo systemctl start hamstack-conham-refresh.service
```

The selected conference page is an operator/display concern; for example a
HamCube Chromium kiosk can open:

```text
https://<hamcube>:8446/dc
```

The upstream CONHAM content is maintained separately from HamStack. Roku
rendering is intentionally separate: Roku is a media client, while the
canonical CONHAM representation remains local HTML.
