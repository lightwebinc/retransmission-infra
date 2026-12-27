# Ansible usage

Shared workflow, requirements, variable precedence, version pins, the `common`
and `perf-tuning` roles, stat-guarded builds (`retry_force_build`,
`retry_local_binary`) and known issues are documented once in
[Ansible operations](https://github.com/lightwebinc/bsv-multicast/blob/main/docs/infra/ansible-operations.md). This page covers what is
specific to `retry-endpoint`.

## Layout

```
ansible/
  site.yml                  Main playbook (redis_nodes, aerospike_nodes, retry_endpoint_nodes plays)
  requirements.yml          Collection dependencies (community.general, ansible.posix)
  group_vars/all.yml        Default variables for all retry-endpoint nodes
  inventory/hosts.example.yml
  roles/
    common/                 Base OS deps + Go toolchain
    perf-tuning/            High-PPS host tuning (UDP buffers, busy-poll, C-states)
    retry-endpoint/         Build + systemd / rc.d unit + config
    networking/             Interface / multicast route / GRE config
    firewall/               nftables (Linux) / pf (FreeBSD) perimeter (simplified)
    redis/                  Optional Redis cache node (redis_nodes group)
    aerospike/              Optional Aerospike CE cache node (aerospike_nodes group)
```

## Role ordering

`site.yml` runs roles in this order on `retry_endpoint_nodes`:

1. `common`: install packages, Go toolchain, journald cap + disk-reclaim timer (Linux); opt-in `--tags os_update` patching
2. `perf-tuning` *(default on; skipped when `perf_tuning_enabled: false`)*: host network/CPU tuning
3. `retry-endpoint`: build binary, install service
4. `networking`: configure `mc_iface`, GRE, multicast route
5. `firewall` *(when `enable_firewall: true`)*: lock down the perimeter

Firewall runs **after** networking so interface names resolve. Optional
`redis_nodes` and `aerospike_nodes` plays (cache-backend hosts) run first.

## Per-host overrides

Because `group_vars/all.yml` has higher precedence than inventory group vars,
the following must be set on each host (not in group vars):

- `mc_iface` and `ingress_iface` (set both to the same NIC)
- `mgmt_cidrs_v4`, `mgmt_cidrs_v6`: firewall allow-list; `group_vars/all.yml` defaults to empty lists
- `ansible_host`, `ansible_user`, `ansible_ssh_private_key_file`

## Common operations

```sh
# Re-deploy retry-endpoint code without touching firewall/networking
ansible-playbook site.yml --tags retry_endpoint

# Update firewall after changing mgmt CIDRs
ansible-playbook site.yml --tags firewall

# Apply high-PPS host tuning (UDP buffers, busy-poll, C-states, irqbalance)
ansible-playbook site.yml --tags perf-tuning

# Target one host
ansible-playbook site.yml -l retry-endpoint-01
```

## Service variables

Every variable in `group_vars/all.yml`, with its default. Keep `retry_version`
at or above `v1.9.5` (earlier releases re-injected proxied cross-domain repairs
by multicast, amplifying repair storms).

### retry-endpoint source and build

| Variable | Default | Notes |
|---|---|---|
| `retry_repo` | `https://github.com/lightwebinc/retry-endpoint.git` | Git source of the service |
| `retry_version` | pinned in `group_vars/all.yml` | Git ref to build (tag, branch, or SHA); keep ≥ `v1.9.5` (see the note in `group_vars/all.yml`), and keep the `retry-endpoint-node` Terraform default in step |
| `retry_install_dir` | `/opt/retry-endpoint` | Clone and build directory |
| `retry_bin_dir` | `/usr/local/bin` | Binary install directory |
| `retry_user` | `retry-endpoint` | Service user |
| `retry_group` | `retry-endpoint` | Service group |
| `retry_local_binary` | `""` | Pre-built local binary to push; empty = clone and build on the host |
| `retry_force_build` | `false` | Rebuild even when a binary already exists (a source build made with another Go release than `go_version`, or from another release or commit of the source, is rebuilt; a `retry_local_binary` is installed as supplied) |
| `go_version` | pinned in `group_vars/all.yml` | Go toolchain; must be at or above the `go` directive in the service go.mod at the pinned tag |
| `go_install_dir` | `/usr/local/go` | Go toolchain install directory |

### Retry-endpoint runtime configuration

| Variable | Default | Notes |
|---|---|---|
| `mc_iface` | `eth0` | **Must be set per-host** (group_vars precedence); the NIC the binary binds (`MC_IFACE`) and the firewall's fabric iface |
| `listen_port` | `9001` | Multicast frame receive (matches proxy/listener egress) |
| `nack_port` | `9300` | NACK receive (listeners dial this) |
| `egress_hoplimit` | `1` | IPv6 multicast hop limit of beacons and multicast retransmits; raise to cross routers |
| `egress_iface` | `eth0` | Retransmission egress interface |
| `egress_port` | `9001` | Retransmission multicast (matches listener ingress) |
| `egress_multicast_loop` | `false` | IPV6_MULTICAST_LOOP on retransmits (collapsed/mesh node only) |
| `retry_tee_listen` | `""` | Tee ingest: loopback address fed by a co-resident proxy/listener -retry-tee, e.g. "[::1]:9002" (empty = off). retry_mc_join_enabled false = tee-only ingest (no multicast join); requires retry_tee_listen. |
| `retry_mc_join_enabled` | `true` |  |
| `subtree_data_enabled` | `false` | BRC-132 subtree-data caching; under `ssm` also set `ssm_bootstrap_subtree_announce` |
| `beef_enabled` | `false` | BRC-148 BEEF plane caching; beef_shard_bits MUST match the proxies. |
| `beef_shard_bits` | `0` |  |
| `cache_ttl_beef` | `60s` |  |
| `shard_bits` | `2` | Must match fabric |
| `mc_scope` | `site` | link \| site \| org \| global (link: no route on FreeBSD, which reserves ff02::/16; sending relies on `IPV6_MULTICAST_IF`, and the run warns) |
| `mc_group_id` | `0x000B` | IANA group-id (default 0x000B = IANA Bitcoin) |
| `source_mode` | `ssm` | Default (`bind_source` is required and `ssm_publishers_static` lists the publishers to (S,G)-join); `asm` is the lab fallback |
| `bind_source` | `""` | per-node source address; REQUIRED when source_mode=ssm |
| `ssm_publishers_static` | `""` | comma-separated publisher addresses (ssm only) |
| `ssm_bootstrap_subtree_announce` | `""` | SSM sources of the subtree-announce group (with subtree_data_enabled) |
| `ssm_bootstrap_manifest` | `""` | SSM sources of the manifest group (rendered only when set) |
| `ssm_bootstrap_beacon` | `""` | SSM sources of the beacon group (rendered only when set) |
| `ssm_bootstrap_refresh` | `30s` | DNS re-resolve interval for SSM bootstrap entries |
| `cache_backend` | `memory` | Or `redis` / `aerospike` |
| `redis_addr` | `""` | Redis address (if cache_backend=redis) |
| `aerospike_hosts` | `""` | comma-separated host:port (required when cache_backend=aerospike); empty leaves Aerospike env unset |
| `aerospike_namespace` | `cache` | Aerospike namespace (must be provisioned; see aerospike role / docs/networking.md) |
| `aerospike_set` | `bre` | Aerospike set |
| `cache_dial_timeout` | `1s` | Backend dial timeout |
| `cache_op_timeout` | `1s` | Backend per-op timeout (fail-open on exceed; Aerospike TTL floor is 1s) |
| `cache_ttl` | `60s` | The service's fallback for a tx, block, subtree or anchor TTL left unset; BEEF is outside it (its own default, 60s). The role renders `cache_ttl_tx`, `_block`, `_subtree` and `_anchor` from these variables, which the template requires, and `cache_ttl_beef` with a `60s` template default, so `cache_ttl` has no effect while those four are nonempty (an empty one is unset to the service, which then applies `cache_ttl`) |
| `cache_ttl_tx` | `60s` | FrameVer V2 (BRC-124/128 regular tx) cache TTL |
| `cache_ttl_block` | `10m` | FrameVer V4 (BRC-131 block control) cache TTL |
| `cache_ttl_subtree` | `5m` | FrameVer V5 (BRC-132 subtree data) cache TTL |
| `cache_ttl_anchor` | `2m` | FrameVer V6 (BRC-134 anchor tx) cache TTL |
| `dedup_window` | `2s` | Cross-instance retransmit dedup window; must be < NACK_BACKOFF_MAX (5s) so lost retransmits can be re-sent |
| `cache_max_keys` | `100000` | Maximum cache entries |
| `rl_ip_rate` | `20000` | Per-IP NACK rate limit. The `rl_*` defaults are sized for object planes (BRC-148/149: one object is thousands of fragments, so one listener's repair burst exceeds the binary's tx-only defaults); tighten on a fabric without an object plane |
| `rl_ip_burst` | `20000` | Per-IP burst |
| `rl_chain_rate` | `1000000` | Max NACKs per window per (srcIP, chainID) |
| `rl_chain_window` | `1m` | Sliding window for per-chain NACK limiter |
| `rl_sequence_max` | `100` | Max requests per LookupSeq per sliding window |
| `rl_sequence_window` | `1m` | Per-LookupSeq sliding window |
| `rl_group_rate` | `20000` | Retransmits per second per (srcIP, groupIdx) |
| `rl_group_burst` | `20000` | Burst size per (srcIP, groupIdx) |
| `rl_throttle_response` | `false` | Emit THROTTLED hint on seq/chain/group throttle |

### Optional binary flags

Each renders only when set: `""`, null or `false` passes nothing (a number,
`0` included, renders), so the binary default applies and an older binary keeps
working.

| Variable | Default | Notes |
|---|---|---|
| `cache_arena_bytes` | `""` | CACHE_ARENA_BYTES: memory backend: one block of this many bytes, allocated at start, is the byte cap (binary default 0 = per fragment) |
| `cache_max_bytes` | `""` | CACHE_MAX_BYTES: memory backend byte cap (binary default 0 = no limit); not read when `cache_arena_bytes` is set |
| `control_group_compat` | `""` | CONTROL_GROUP_COMPAT: asm-only (binary default) \| both \| derived; prefix of the BRC-129 0xFFFD groups advertised into |
| `dedup_breaker_window` | `""` | DEDUP_BREAKER_WINDOW: after a dedup claim fails, skip claims this long (the frame goes out at once); `0s` = no breaker (binary default 5s). Read by binaries with lightwebinc/retry-endpoint#47; the pinned `retry_version` v1.20.2 ignores it |
| `dedup_claim_timeout` | `""` | DEDUP_CLAIM_TIMEOUT: how long a cross-instance dedup claim may wait on the backend before it fails open; must be > 0, the binary refuses `0s` (binary default 25ms). With `cache_backend` redis or aerospike it applies only while it is shorter than `cache_op_timeout` and the claims get a client of their own; otherwise they share the frame client and wait up to `cache_op_timeout` (logged at startup). With `memory` the claims need `redis_addr` and always use this timeout on that Redis client; if the client cannot be opened, cross-instance dedup is off (logged). Read by binaries with lightwebinc/retry-endpoint#47; the pinned `retry_version` v1.20.2 ignores it |
| `retry_ingress_gro` | `false` | INGRESS_GRO: UDP_GRO on each multicast ingress socket (Linux; a kernel without it is logged) |
| `retry_ingress_procs` | `""` | INGRESS_PROCS: processing goroutines per ingress socket (binary default 4) |
| `retry_ingress_queue_depth` | `""` | INGRESS_QUEUE_DEPTH: datagrams queued between receive loop and processors (binary default 1024) |
| `retry_ingress_recv_buf_bytes` | `""` | INGRESS_RECV_BUF_BYTES: SO_RCVBUF per ingress socket (binary default 64 MiB, clamped by net.core.rmem_max) |
| `retry_ingress_workers` | `""` | INGRESS_WORKERS: multicast ingress workers, each joining every Nth group on its own socket (binary default 1) |
| `retry_pprof_listen` | `""` | PPROF_LISTEN: loopback address serving net/http/pprof, e.g. "127.0.0.1:6071" (empty = off) |

### BRC-126 cross-domain NACK relay (one-hop). OFF by default.

| Variable | Default | Notes |
|---|---|---|
| `proxy_enabled` | `false` | BRC-126 one-hop NACK relay to `upstream_retry_endpoints` (tuning: `proxy_workers`, `proxy_queue`, `proxy_timeout`, `proxy_max_endpoints`, `proxy_dedup_window`) |
| `upstream_retry_endpoints` | `""` | comma-separated upstream host:port (required when proxy_enabled) |
| `proxy_workers` | `4` | concurrent upstream fetches |
| `proxy_queue` | `1024` | queued relay requests before shedding |
| `proxy_timeout` | `300ms` | per-fetch upstream deadline; MUST exceed upstream RTT |
| `proxy_max_endpoints` | `0` | cap on upstreams tried per gap (0 = all) |
| `proxy_dedup_window` | `60s` | suppress duplicate upstream fetches for the same gap |
| `nack_addr` | `""` | Explicit IPv6 for NACK bind + ADVERT; empty = auto-detect |
| `beacon_enabled` | `true` | Enable ADVERT beacon multicasting |
| `beacon_tier` | `0` | 0 = closest to source |
| `beacon_preference` | `128` | Weighting within tier; higher = more preferred |
| `beacon_interval` | `60s` | Beacon multicast interval |
| `beacon_port` | `9300` | Destination UDP port of ADVERT beacons; must equal the listeners' beacon port |
| `beacon_scope` | `site` | site \| org \| global \| both \| all |
| `beacon_flags_unicast` | `false` | Advertise unicast retransmit capability |
| `beacon_flags_multicast` | `true` | Advertise multicast retransmit capability |
| `beacon_flags_draining` | `false` | Set true during planned maintenance |
| `suppress_ack` | `false` | Suppress ACK responses (high-volume mode) |
| `suppress_miss` | `false` | Suppress MISS responses |
| `num_workers` | `0` | 0 = runtime.NumCPU() |
| `metrics_addr` | `:9400` | Metrics endpoint |
| `otlp_endpoint` | `""` | OTLP gRPC push; empty disables |
| `otlp_interval` | `30s` | OTLP metric export cadence |
| `log_format` | `json` | text \| json (json for fleet aggregation) |
| `log_level` | `info` | debug\|info\|warn\|error; runtime-togglable via POST /loglevel + SIGHUP |
| `trace_sampling` | `0` | 0..1 trace head sampling (0 = off; exports via otlp_endpoint) |
| `drain_timeout` | `0s` | Pre-shutdown drain |
| `instance_id` | `""` | OTel service.instance.id; empty = hostname |
| `retry_debug` | `false` |  |

### Firewall perimeter (simplified for UDP)

| Variable | Default | Notes |
|---|---|---|
| `enable_firewall` | `true` | Set `false` for labs only |
| `mgmt_cidrs_v4` | `[]` | **Must be set per-host**; SSH + metrics allow-list |
| `mgmt_cidrs_v6` | `[]` | SSH / metrics scrape allow-list (IPv6). |

### Networking

| Variable | Default | Notes |
|---|---|---|
| `ingress_mode` | `ethernet` | Or `gre` |
| `ingress_iface` | `eth0` | **Must be set per-host** and equal `mc_iface`; the NIC the `networking` role configures (netplan / rc.conf, multicast route) |
| `manage_netplan` | `true` | set false where the OS image / lab manages netplan itself |
| `gre_outer_proto` | `ipv6` | ipv6 \| ipv4 |
| `gre_iface` | `gre6-retry` | Tunnel interface name |
| `gre_inner_ipv6` | `""` | IPv6 address/prefix assigned to tunnel |
| `gre_local_ip6` | `""` | Local outer endpoint (ipv6 outer) |
| `gre_remote_ip6` | `""` | Remote outer endpoint (ipv6 outer) |
| `gre_local_ip4` | `""` | Local outer endpoint (ipv4 outer) |
| `gre_remote_ip4` | `""` | Remote outer endpoint (ipv4 outer) |

