# ee-arch-example2

Official **Arction** reference **Architecture Project** modeling a realistic **Central Compute + Front/Rear Zonal** automotive E/E architecture across **ADAS**, **Cockpit**, **Body**, and **Powertrain** domains.

## Reviewing the 1.0.0 model

The central and zonal controllers use the hardware kind `ecu`. Their names and wiring describe their roles. Use Arction 1.0.0 to validate this project and refresh its seven schemas.

In **Communication Topology**, select **Automotive Ethernet 10G Backbone** in the Networks bar or `net-eth-backbone` in the Explorer. Under **Protocol & Timing Constraints**, follow VLAN 10 and queue 6 to `if-front-camera-stream`. Its 20 ms maximum latency is a declared requirement. The bandwidth budget accounts for 450 Mbps of peak camera traffic on each traversed link. Both CAN-FD buses declare 500 kbps arbitration and 5000 kbps data rates, with explicit 5 Mbps budgets.

### Inspecting VLAN membership

The canvas shows the switch inside the CCU and four physical backbone Links. The Ethernet Network groups these Links and holds the VLAN catalog. Selecting it highlights the devices and ports on the backbone. The dedicated camera Link and shared CAN-FD buses stay visible but dimmed.

The switch ports p0 through p3 each declare `ethernet.vlan_network: net-eth-backbone` in [central-compute.yaml](physical/nodes/central-compute.yaml). All four backbone Links in [backbone.yaml](physical/networks/backbone.yaml) inherit that Network through their `to_port` bindings. The CCU and ZCU Links use explicit VLAN allowlists. The display Link relies on its access ports. The dedicated camera Link has no catalog on either endpoint and remains independent.

In Desktop, select `link-zcu-front-backbone`. The **Network** selector shows **(inherit: net-eth-backbone)**. Port p1 supplies the catalog for both ends of this Link. Configuring a different Network on the Front ZCU endpoint would trigger a conflict. The unwired p4 can still have a VLAN without adding a Link.

Use the **VLAN** selector to check the switch wiring.

- **10 · ADAS** highlights p0, p1 and p2 and all three Links to the CCU and zonal controllers.
- **20 · Cockpit** highlights p0 and p3 and both Links between the CCU, switch and display.
- **30 · Diagnostics** highlights p0 and the unwired p4. Choose **Focus** to see just the CCU uplink. Choose **Back to Overview** to restore the full diagram.

To inspect the configuration in Desktop, select `node-eth-switch` and open **Manage Ports…**.

| Switch port | Destination | Untagged (PVID) | Tagged | Link allows |
|---|---|---|---|---|
| p0 | CCU | 10 ADAS | 20 Cockpit, 30 Diagnostics | 10, 20, 30 |
| p1 | Front ZCU | 10 ADAS | — | 10 |
| p2 | Rear ZCU | 10 ADAS | — | 10 |
| p3 | Cockpit display | 20 Cockpit | — | No extra restriction |
| p4 | Reserved gateway expansion | 30 Diagnostics | — | Unwired |
| p5 | Reserved service port | — | — | Unwired |

To assign a VLAN to the remaining unconfigured port p5, choose the backbone in **VLAN Network** and select an existing PVID. Queue 6 remains a separate priority constraint for the camera stream.

### Following a VLAN across the switch

Select [`if-display-video`](logical/cockpit.yaml) in the Explorer. **Protocol & Timing Constraints** shows **Inferred VLAN 20**. The Interface omits `vlan_id`. The CCU and switch p0 carry VLAN 20 tagged, while switch p3 and display eth0 carry it untagged. Only VLAN 20 works on both Links. The inferred route carries 420 Mbps peak on each Link.

For a negative test in a disposable copy, set `allowed_vlans: [10]` on the display Link. Run `arction-cli check .` to see `vlan_unreachable`. Restore the Link and change only p3 from PVID 20 to tagged VLAN 20 to reproduce `vlan_tag_mismatch` against display eth0.

## Architecture Highlights

- **Central Compute + Zonal Topology**:
  - `node-ccu` (`ecu`) partitioned into three isolated **ComputePartitions**: `part-adas-soc` (ADAS SoC & NPU), `part-cockpit-soc` (Digital Cockpit IVI SoC), and `part-safety-mcu` (ASIL-D Safety MCU Island).
  - `node-zcu-front` and `node-zcu-rear` (`ecu`) aggregating regional sensors, actuators, and domain ECUs.
- **Communication Networks**:
  - `net-eth-backbone` (10G Automotive Ethernet backbone) interconnecting `node-ccu`, `node-zcu-front`, `node-zcu-rear`, and `node-ivi-display`, plus a 1G point-to-point camera link (`link-front-camera-zcu`) with an explicit multi-hop `InterfaceRoute`.
  - `net-canfd-front` and `net-canfd-rear` (5 Mbps CAN-FD zonal buses) demonstrating automatic shortest multi-hop gateway inference across Zone Controllers, alongside zero-external-load intra-Node interfaces on `node-ccu`.
- **48V / 12V Cascading & N-1 Redundant Power Distribution**:
  - Dual 48V rails (`rail-48v-primary`, `rail-48v-backup`) feeding `node-pdu-primary` and `node-pdu-secondary` with N-1 worst-case 100% redundant feeds to `node-zcu-front`, `node-zcu-rear`, and `node-ccu`.
  - Multi-level 48V → 12V DC-DC cascading (`efficiency: 0.94` for CCU, `0.92` for Zone Controller eFuse outputs) and per-mode (`sleep`, `standby`, `normal`, `peak`) dark-current limits (`mode_limits`).
- **Intentional Near-Threshold `Warning` Hotspots**:
  - `net-canfd-front`: **76.3%** bandwidth utilization (`3.81704 / 5 Mbps`, exceeding the `70.0%` network warning threshold while staying below `85.0%` error).
  - `node-ccu / part-adas-soc`: **76.0%** NPU utilization (`152.0 / 200.0 TOPS`, exceeding the `70.0%` compute warning threshold while staying below `90.0%` error).

## Repository Layout

```text
ee-arch-example2/
├── arction.yaml                  # Project manifest, PowerModes, and Budget thresholds
├── teams.yaml                    # Teams (with GitHub handles) and Domains
├── logical/                      # Domain-owned LogicalFunctions and Interfaces
│   ├── adas.yaml
│   ├── body.yaml
│   ├── cockpit.yaml
│   └── powertrain.yaml
├── physical/
│   ├── nodes/                    # CCU, Zone Controllers, PDUs, sensors, displays, ECUs
│   ├── networks/                 # 10G Ethernet backbone and Front/Rear CAN-FD buses
│   └── power/                    # 48V primary/backup rails and 12V cascading eFuses
├── allocations/                  # FunctionAllocations and explicit InterfaceRoutes
├── .arction/schemas/             # Exported Draft-07 JSON Schemas (from arction-cli)
├── .vscode/settings.json         # VS Code YAML schema bindings for autocomplete & validation
└── .github/
    ├── CODEOWNERS                # Auto-generated file-level team ownership rules
    └── workflows/
        ├── pr-review.yml         # Caller workflow invoking Arction's reusable PR review workflow
        └── deploy-pages.yml      # Caller workflow publishing the static GitHub Pages viewer
```

## Teams & Domains

| Domain | Team | GitHub Handle |
| :--- | :--- | :--- |
| E/E Platform & Backbone (`domain-platform`) | E/E Platform & Architecture Team | `@arction-example/ee-platform` |
| ADAS (`domain-adas`) | ADAS & Autonomous Driving Team | `@arction-example/adas` |
| Cockpit (`domain-cockpit`) | Digital Cockpit & IVI Team | `@arction-example/cockpit` |
| Body (`domain-body`) | Body & Comfort Electronics Team | `@arction-example/body` |
| Powertrain (`domain-powertrain`) | Powertrain & Energy Systems Team | `@arction-example/powertrain` |

## Validation & IDE Setup

Validate the architecture, budgets, and `CODEOWNERS` using `arction-cli`:

```bash
# Run full structural, ownership, network, power, and compute budget checks
arction-cli check .
arction-cli check . --format json

# Verify .github/CODEOWNERS matches resolved file-level entity Owners
arction-cli sync-codeowners . --check

# Regenerate .github/CODEOWNERS after adding or reassigning entities
arction-cli sync-codeowners .

# Verify or refresh exported Draft-07 JSON Schemas for VS Code YAML validation
arction-cli export-schema --out-dir .arction/schemas --check
arction-cli export-schema --out-dir .arction/schemas
```

Opening this repository in VS Code with the [YAML extension (`redhat.vscode-yaml`)](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) automatically loads `.vscode/settings.json` and provides inline autocomplete and strict typed unit-suffixed validation from `.arction/schemas/`.

## Pull Request Governance

Every pull request targeting `main` runs [`.github/workflows/pr-review.yml`](.github/workflows/pr-review.yml), which invokes Arction's reusable `pr-review.yml` workflow (`auto-ee-arch/arction/.github/workflows/pr-review.yml@v1.0.0`) using the pinned prebuilt `arction-cli` binary (no Rust or Node.js toolchain installation required):

- Validates the architecture (`arction-cli check`), verifies `.github/CODEOWNERS` (`arction-cli sync-codeowners --check`), and computes semantic diffs, **Budget** deltas, and impacted **Teams** (`arction-cli diff`).
- Posts and updates a single sticky PR comment highlighting the two intentional near-threshold warnings without blocking merge, while failing CI on any `Error` diagnostic or stale `CODEOWNERS`.
- Enterprise GitHub Enterprise Server (GHES) or air-gapped deployments can mirror the checksummed release artifacts internally and pass `release_base_url` (and optionally `auto_request_reviewers: true`) in the caller workflow.

## GitHub Pages Viewer Deployment

Pushes to `main` (and manual `workflow_dispatch` runs) trigger [`.github/workflows/deploy-pages.yml`](.github/workflows/deploy-pages.yml), which invokes Arction's reusable `deploy-pages.yml` workflow (`auto-ee-arch/arction/.github/workflows/deploy-pages.yml@v1.0.0`) with zero Rust or Node.js toolchain installation:

- Downloads and SHA-256 verifies pinned prebuilt `arction-cli` and `arction-pages-ui` artifacts (supporting an optional `release_base_url` override for GHES or air-gapped mirrors).
- Assembles the compiled `model.json` and `arction-pages-ui` static assets into a ready-to-deploy GitHub Pages directory that loads cleanly under `/ee-arch-example2/` with all four interactive views (Logical Interfaces, Communication Topology, Power Topology, Allocation & Load) and zero external network dependencies.
- Publishes the assembled static viewer via GitHub Pages (`actions/upload-pages-artifact` and `actions/deploy-pages`).
