# Tools and synthetic data

All data is synthetic and lives in `index.html` (constants `ALARMS`, `N`, `CHANGES`, `TICKETS`, `EVENTS`, `POLICY`).

## Tools

All tools are read-only JavaScript functions. Unknown node ids return an error listing the known ids ("errors that teach").

| Tool | Input | Returns |
|---|---|---|
| `get_active_alarms` | `node` (optional) | Active alarms, filtered by node |
| `get_kpis` | `node` | Node type and current KPIs/counters |
| `get_topology` | `node` | Neighbours, backhaul, redundancy (SNMP community redacted by hook) |
| `get_change_log` | `node` | Recent config/software changes |
| `search_tickets` | `query` | Top 3 past tickets by keyword match, from history and the knowledge base |
| `get_external_events` | `node` | Regional weather/events and the maintenance-window policy |

## Synthetic network

| Node | Type | Region |
|---|---|---|
| DFW-0412 | gNodeB, Nokia AirScale | Dallas–Fort Worth |
| DAL-PE-02 | PE router, Cisco ASR | Dallas |
| HOU-MW-17 | Microwave link | Houston |
| UPF-AUS-01, UPF-AUS-02 | 5G SA UPF pool | Austin |
| FTW-0099 | gNodeB, Samsung | Fort Worth |
| PLN-MW-03 | Microwave hub link, Nokia Wavence | Plano |
| PLN-0301 … PLN-0307 | gNodeBs | Plano |

## Sample alarms (inbox)

| Scenario | Node | Severity | Intended root cause |
|---|---|---|---|
| Sleeping cell | DFW-0412 | MAJOR | Cell C2 zero traffic, no HW alarm |
| BGP session down | DAL-PE-02 | CRITICAL | ACL change CHG-88123 blocks TCP/179 |
| MW RSL degradation | HOU-MW-17 | MINOR | Rain fade, will self-clear |
| UPF session overload | UPF-AUS-01 | MAJOR | Stadium concert traffic surge |
| gNodeB memory leak | FTW-0099 | WARNING | Known 24.R2.1 cpri_mgr leak |
| Cluster outage | PLN-MW-03 + 7 gNodeBs | CRITICAL | Failed near-end ODU on hub link; sites are symptoms |
| Flapping door sensor | DFW-0412 | WARNING | Sensor noise |

Policy: maintenance window 00:00–04:00 local; service-affecting changes on P3/P4 faults must be scheduled in it.

## Replacing with real data

Each tool is a single function (`fn`) in the `TOOLS` array. To connect a lab system, replace a function body with a call to that system's read-only API (vendor EMS/NMS, ServiceNow, a KPI store). Keep the input/output shape so the prompts don't change.
