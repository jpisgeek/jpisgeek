<p align="center">
  <img src="assets/header.svg" alt="Terminal running figlet: jpisgeek. senior systems engineer // datacenter · homelab · privacy-first" />
</p>

<p align="center"><a href="https://blog.slogd.net">Blog · blog.slogd.net</a></p>

```text
$ neofetch
  ┌──────────────────────┐    jason@jpisgeek
  │ ░░░░░░░░░░░░   o o o │    ──────────────
  ├──────────────────────┤    role ...... senior systems engineer // datacenter
  │ ▓▓▓▓▓▓▓▓▓▓▓▓   o o o │    lab ....... homelab, self-hosted
  ├──────────────────────┤    stack ..... TrueNAS · Firewalla · Swamp · Herdr
  │ ════════════   o o o │    ai ........ Claude Code · Codex via Herdr; LM Studio local
  ├──────────────────────┤    mail ...... Proton
  │ ░░░░░░░░░░░░   o o o │    langs ..... TypeScript · Shell
  ├──────────────────────┤    policy .... privacy-first, by default
  │ ▓▓▓▓▓▓▓▓▓▓▓▓   o o o │    motto ..... build it when nothing fits
  └──────────────────────┘    uptime .... on github since 2020
```

```diff
$ systemctl status slog-bog
● slog-bog.service - Public swamp extensions
     Loaded: loaded (github.com/jpisgeek/slog-bog; enabled; preset: unopinionated)
+    Active: active (running) since Sat 2026-08-22
   Provides: ~30 extensions: TrueNAS · Firewalla · Caddy · Hyper-V · Proton · host health · …
       Lang: TypeScript
```

<sub>&rarr; [jpisgeek/slog-bog](https://github.com/jpisgeek/slog-bog)</sub>

```text
$ ls ~/public
nightwire            Herdr theme: Static Noir colors, fleet placement by machine and pane
slog-bog             public Swamp extensions for the homelab
herdr-swamp-layout   Herdr layout and mods for the swamp CLI
shepherd-the-herd    runnable local rehearsal for the Herdr and Codex guide
neon-custom          Herdr theme: violet, acid green and hot pink
```

```ini
# $ cat /etc/jpisgeek.conf
[principles]
privacy      = first             ; respected by default, not by setting
ownership    = explicit          ; every system has an owner
abstractions = long-lived        ; durable beats clever
tools        = build-your-own    ; when nothing off the shelf fits
reversible   = always            ; logs, receipts, rollback

[runtime]
location     = homelab
telemetry    = off
```

```console
$ logout
Connection to jpisgeek closed.
```

<p align="center"><sub>No trackers, no third-party widgets. Plain text and one self-hosted SVG (<code>assets/gen_header.py</code>).</sub></p>
