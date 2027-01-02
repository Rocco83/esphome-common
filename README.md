# esphome-common

Shared ESPHome code for my projects, used as a git submodule. Each project
includes only the files it needs:

- **MCP23017 / I2C tools** (`mcp_tools.h`, `mcp_tools.yaml`): only projects with MCP23017 expanders
- **Diagnostics** (`diagnostics.yaml`): every device - heap, reset reason, boot count, uptime, component error, low memory
- **Home Assistant** (`ha/`): the blueprints that watch the diagnostics on every device

Formerly `esphome-mcp-tools` (GitHub redirects the old URL).

## MCP23017 / I2C tools

Portable I2C / MCP23017 diagnostics.

- `mcp_tools.h`: `dump_mcp23017()`, `i2c_scan()`, and `McpHealth`, a register health
  monitor (IPOL set, IODIR/IOCON drift, output readback, NACK)
- `mcp_tools.yaml`: package with the `dump_mcp23017_registers(addr)` and `i2c_bus_scan`
  scripts

## Use

```sh
git submodule add https://github.com/Rocco83/esphome-common.git mcp_tools
```

```yaml
esphome:
  includes:
    - mcp_tools/mcp_tools.h

packages:
  mcp_tools: !include
    file: mcp_tools/mcp_tools.yaml
    vars:
      i2c_id: bus_i2c
```

## What the health check verifies

`McpHealth::check()` reports an issue if any of these fails. Two kinds:

**Absolute invariants** — true of any healthy MCP23017, whatever the project:

| Check | Why it matters |
|---|---|
| Chip answers (no NACK) | gone from the bus |
| `IOCON` read from `0x0A` == read from `0x0B` | it is **one physical register** mirrored at both addresses. Two different values is impossible on working silicon. This is the check that identified a chip which had looked merely "flaky" for weeks, reporting `0x42` / `0x00`. |
| `IPOL == 0` | ESPHome inverts in software. A stray `0xFF` here silently reports every input as its opposite — a whole floor shown as ON. |
| `DEFVAL == 0` | never written by ESPHome, so a non-zero value means something wrote a register nothing should write: a corrupted transaction. |

**Drift from baseline** — `IODIR`, `GPPU`, `GPINTEN` and `IOCON` are captured on
first sight and compared from then on, so no project-specific expected values
need configuring. `GPINTEN` doubles as a stuck-bit test: a bit that will not
accept a write is a damaged register.

Plus, for pins configured as outputs, that the real pin level matches `OLAT` —
i.e. the drivers are still driving.

**Baseline blind spot:** the baseline is only taken from a chip that passes the
absolute invariants. A wrong `IODIR`, `GPPU` or `GPINTEN` at the first check, with
the invariants fine, still becomes the reference.

**What "clean" does NOT cover:** whether the GPIO register still tracks the
physical pins. A chip can report every register correctly and still have a
frozen GPIO. Use `gpio_moving()` for a hint, or ground a pin and read it back
for proof.

## Clean-up at boot

An ESP reboot does not reset the chips unless their RESET pin is wired, so values
left by an old glitch stay. `mcp_tools.yaml` runs `clean_leftovers()` on every
chip in `mcp_addrs` after the I2C bus starts and before the MCP components do. It
sets `IPOL`, `GPINTEN`, `DEFVAL`, `INTCON` and `IOCON` back to 0, writing only what
is not 0. `IODIR`, `GPPU` and `OLAT` are left alone: changing them moves real pins.

## Repair

`repair()` / `repair_all()` rewrite only the registers that drifted, forcing
`IPOL` to 0 and the rest back to baseline, then read back to confirm. A write
that does not stick is logged as such — that is the signature of real damage,
as opposed to a corrupted transaction, which repairs cleanly.

Writes happen only when something is actually wrong: on a marginal bus every
extra transaction is itself a risk.

Health check from your own interval:

```yaml
interval:
  - interval: 10s
    then:
      - lambda: |-
          std::string d;
          bool dirty = mcp_tools::health().check_all(id(bus_i2c), d, {0x20, 0x24});
```

Buttons stay in the project file (one per chip), see the header of `mcp_tools.yaml`.

## Update in a project

```sh
git submodule update --remote mcp_tools && git add mcp_tools && git commit -m "Bump mcp_tools"
```

Clone a project with `git clone --recurse-submodules`, or run
`git submodule update --init` afterwards.

## Diagnostics

```sh
git submodule add https://github.com/Rocco83/esphome-common.git common
```

(projects that already have the submodule as `mcp_tools` use that path instead)

```yaml
packages:
  diag: !include common/diagnostics.yaml
```

| Entity | What |
|---|---|
| Heap Free, Heap Largest Block | `debug` sensors, every 60 s |
| Reset Reason | why the last restart happened (power-on, watchdog, brownout, OTA, ...) |
| Boot Count | restarts since the package was added, kept in flash (written at once, so reboot loops are counted) |
| Uptime | seconds |
| Component Error | problem sensor: on when any component is in error, e.g. a chip that did not answer at boot; the boot log says which |
| Low Memory | problem sensor: on when free heap **or** largest block falls below `diag_heap_alert_pct` % of its value `diag_baseline_delay` after boot |

Defaults, overridable in the device's own `substitutions:`:

| Substitution | Default | Meaning |
|---|---|---|
| `diag_heap_alert_pct` | `"50"` | Low Memory threshold, % of the baseline |
| `diag_baseline_delay` | `10min` | when the baseline is taken after boot |
| `diag_prefix` | `""` | prefix for entity names (`"${friendly_name} "` for configs that put the name in every entity) |

A device that already defines its own heap / reset reason / uptime sensors
must drop them when it includes the package (duplicate entities).

## Home Assistant: blueprints in ha/

| Blueprint | Runs your actions when |
|---|---|
| `esphome_unexpected_restart.yaml` | a device restarts (OTA restarts are skipped if it exposes Reset Reason) |
| `esphome_low_memory.yaml` | Low Memory turns on |

Each one covers every device using `diagnostics.yaml`: entities are found by
suffix (`_uptime`, `_reset_reason`, `_low_memory`, `_heap_free`,
`_heap_largest_block`, and `_mcp_ultimo_riavvio` where present).

Import the file's GitHub URL in Settings > Automations > Blueprints and set the
actions. Home Assistant does not update blueprints by itself: after a change
here, use "Re-import blueprint".
