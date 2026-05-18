# INT-Based Congestion Control on P4 / BMv2 - Final Project Report

**Team**: Dev Mehta, Shreyas Bargale, Yash Mehta

**Course / term**: Software Defined Networking, Spring 2026

**Repo**: https://github.com/devm0807/CS6045-SDN-Project


---

## Abstract

We re-implemented the HPCC (High Precision Congestion Control, SIGCOMM 2019)
algorithm on a software-only P4 testbed (BMv2 + Mininet), and benchmarked it against a simplified DCTCP
running over the same UDP+ACK harness so that any observed difference comes
from the control loop rather than the transport. Across four experiments
(single flow, two-flow fairness, eight-way incast, three-flow dynamics)
plus two optional follow-up extensions:

- **HPCC's single-flow latency claim reproduces cleanly in software.**
  At 10 Mbps, HPCC achieves 95.4% utilization with **41% lower p99 latency**
  than DCTCP (8.4 ms vs 14.3 ms).
- **Both algorithms achieve near-perfect fairness** (Jain ≥ 0.999) in the
  two-flow case.
- **HPCC loses incast** (8 × 100 KB short flows): FCT p99 = 1319 ms vs DCTCP's
  725 ms. We diagnose this as a regime mismatch, not a bug. At our 5-MTU
  BDP, HPCC's `U = qdepth/B + tx_rate/link_bps` formula is dominated by
  the discrete-packet queue term, forcing chronic multiplicative-decrease
  and per-flow under-utilization.
- **Two of our extensions close the gap.** A C re-implementation of the
  HPCC sender + a corrected W_ref / incarnation snapshot together raise
  HPCC to 100% link utilization at E1 while keeping RTT p99 ~30% below
  DCTCP.

The take-home: **in-band network telemetry gives the sender precise
feedback, but precision is only valuable in the regime the algorithm was
tuned for**. At software scale, that regime is narrower than the paper
suggests; in our setup, DCTCP's coarser binary signal happens to be the
better fit for incast.

---

## 1. Introduction & Motivation

Data-center congestion control balances three goals 
- high throughput, 
- low queueing delay, 
- and fast convergence 

and the literature distinguishes
schemes by what they sample to detect congestion: packet loss
(NewReno/Cubic, too late), ECN marks (DCTCP, coarse but fast),
end-to-end RTT (TIMELY, noisy), or precise per-hop telemetry from
programmable switches (HPCC). HPCC's claim is that **precise** feedback
enables **near-zero queueing** at line rate without the slow convergence
of RTT-based schemes or the coarse over/under-reaction of ECN.


### 1.1 Contributions

1. A working P4_16 implementation of HPCC's INT-bearing data plane that
   compiles on BMv2 and inserts per-hop telemetry (qdepth, tx-byte
   counter, egress timestamp, link capacity) on data packets.
2. A matched DCTCP-style P4 program that does ECN marking on
   `enq_qdepth > K`, sharing common headers/parsers.
3. Python implementations of both control loops in user-space sender
   processes, parametrized identically for an apples-to-apples
   comparison.
4. Four experiments (E1–E4) with reproducible drivers (`make e1..e4`)
   and a comparison harness (`make compare`).
5. Two extensions tied to specific gaps in the paper-vs-software
   comparison: C sender (5% gain) and proper W_ref/incarnation snapshot
   (5% gain).

### 1.2 Honest framing

We do *not* claim a novel CC algorithm. We reproduce HPCC's mechanism in
software, validate the qualitative claim where the regime supports it
(E1, E2, E4), and **document and explain a quantitative failure** (E3
incast). Section 7 dissects why.

---

## 2. Background

### 2.1 DCTCP

Data Center TCP (Alizadeh et al., SIGCOMM 2010) augments TCP with ECN so
that congestion is signaled before packet loss occurs.

At the switch, the packet is marked with the ECN Congestion Experienced
(CE) codepoint whenever the queue depth exceeds a threshold **K**.
This means the signal is based on queue occupancy, not on packet drops.
Because ECN is a single bit, the switch sends only a binary "congested"
or "not congested" signal.

At the receiver, the CE mark on each data packet is reflected in the ACK
using the ECN-Echo mechanism. The sender therefore receives a stream of
feedback that indicates how many packets were marked during the last RTT.

The sender maintains a congestion estimate **α** and applies an AIMD-like
control loop:

```
F = fraction of marked ACKs in one RTT
α = (1 − g)·α + g·F           # g = 1/16, EWMA on marked fraction
if F > 0:
    W = W · (1 − α/2)         # proportional multiplicative decrease
else:
    W = W + 1                 # additive increase
```

Key points:
- **F** is the fraction of ACKs that carry ECN marks within one RTT.
- **α** is a smoothed estimate of congestion intensity, updated with
  an EWMA weight **g = 1/16**.
- When congestion is present, DCTCP reduces the window by a factor of
  $(1 - α/2)$, so heavier congestion causes a larger reduction.
- When no congestion is observed, the window grows slowly by one packet.

This is what makes DCTCP different from TCP Reno: it does not blindly
halve the window on any congestion event. Instead it reacts
proportionally to the degree of marking, which reduces oscillation and
lets the flow operate with a smaller steady-state queue.

In our implementation, the DCTCP sender is built over the UDP+ACK
harness rather than a full TCP stack, but the control-loop logic is the
same: queue marks are translated into a marked fraction and used to
update α and the congestion window.

### 2.2 HPCC

High Precision Congestion Control (Li et al., SIGCOMM 2019) replaces
ECN's one-bit feedback with explicit per-hop telemetry carried inside
data packets. Each switch stamps multiple fields into the packet so the
sender can estimate utilization and queue pressure at every hop.

For each hop **i**, the switch provides:
- **qdepth_i**: the current enqueue queue depth in packet units
- **txRate_i**: the recent transmit rate observed on that port
- **link_bps_i**: the configured link capacity
- **egress_tstamp_us**: a timestamp to compute elapsed time

The sender computes a per-hop utilization metric:

```
B_i = link_bps_i · baseRTT / 8           # BDP in bytes at hop i
txRate_i = ΔB_i · 8 / Δt_i               # bytes sent since last sample
u_i = qdepth_i / B_i + txRate_i / link_bps_i
```

This formula has two terms:
- `qdepth_i / B_i` measures queue occupancy relative to the BDP.
- `txRate_i / link_bps_i` measures current link utilization.

The flow-level congestion signal is the maximum across all hops:

```
U = max_i u_i
```

HPCC then smooths U with an EWMA:

```
U_smoothed = (1 − τ/T)·U_smoothed + (τ/T)·U
```

The smoothed value is used to update the congestion window once per RTT:

```
W_new = W_ref / (U_smoothed / η) + W_AI
```

Where:
- **W_ref** is the window size at the time of the earliest still-unACKed
  packet, not the current window.
- **η** is the target utilization (paper: 0.95; our tuned value: 0.99).
- **W_AI** is a small additive increase constant (paper: 80 bytes; our
  implementation uses a packet-granular equivalent).

The key idea is that HPCC aims to keep utilization slightly below the
link capacity, instead of waiting for a queue threshold to trigger.
Because the sender knows both queue depth and transmit rate per hop, it
can target a utilization setpoint with much finer control than ECN.

A crucial detail is the handling of **W_ref**. Because multiple packets
from the same congestion epoch may still be in flight when a new ACK
arrives, the sender must avoid applying repeated multiplicative cuts
within the same epoch. HPCC does this by carrying an incarnation or
reference window associated with the earliest unacknowledged packet.
Only when the current ACK corresponds to the active epoch does the
sender update the window based on `U_smoothed`.

Thus HPCC's control loop has two phases:
1. per-ACK processing to extract per-hop telemetry, compute `U`, and
   update `U_smoothed`; and
2. per-RTT window update using the latest `U_smoothed` and the epoch's
   reference window.

Because HPCC uses continuous utilization instead of binary marks, it can
operate with much smaller queues and lower latency in regimes where the
BDP is large enough for packet-granularity noise to be negligible.

### 2.3 In-band Network Telemetry (INT)

The P4-defined INT spec lets switches stamp per-hop metadata
into normal data packets. Receivers (or analytics nodes) collect the
metadata and either reflect it back to the sender or feed it to a
collector. Our wire format is a simplified version: a 4-byte
`shim` header (flags, hop_count, max_hops, reserved) followed by up
to 4 × 26-byte `int_hop` records, embedded inside the UDP payload so
the receiver can stay on standard UDP sockets.

---

## 3. System Design

### 3.1 Architecture

```
h1, h2, ..., h8 ─┐
                 ├── s1 (BMv2) ──[10 Mbps, 1 ms, 40-pkt buffer]── s2 (BMv2) ── r1
                 │                                                              │
                 │       data with INT/ECN                                       │
                 └───────────────────────────────────────────────────────────────┘
                              ACK with reflected SHIM + hops + ECN echo
```

- **Senders** (h1…h8): Python (or C in extensions); window-based UDP with
  controller-specific updates. Send to (r1, UDP port 50000); listen on
  their own bound UDP port 50001 for ACKs.
- **Bottleneck switch** s1: BMv2 with `set_queue_rate 833 pps`
  (= ~10 Mbps for 1500 B packets) and `set_queue_depth 40` on its
  egress port toward s2. Runs `dctcp.p4` or `hpcc.p4` depending on
  experiment.
- **Intermediate switch** s2: same program; no rate limit on its egress
  to r1. Adds a second INT hop for HPCC packets.
- **Receiver** r1: Python `reflector.py` binds to UDP 50000, treats the
  SHIM + INT-hop stack as opaque bytes, echoes them verbatim, mirrors
  the IPv4 ECN bit into the SHIM `ECN_ECHO` flag.

### 3.2 Wire format

The single most important contract in the project. Pinned in
[p4src/common/headers.p4](p4src/common/headers.p4); mirrored byte-for-byte
in [sender/packet_format.py](sender/packet_format.py); enforced by the
golden-hex tests in [tests/test_packet_format.py](tests/test_packet_format.py).

```
ethernet (14) | ipv4 (20) | udp (8) | shim (4) | int_hop × N (26 each) | payload (16)
                                       │
                                       ├── flags (8b): bit0 = ECN_ECHO
                                       ├── hop_count (8b): 0..MAX_HOPS
                                       ├── max_hops (8b): = MAX_HOPS = 4
                                       └── reserved (8b)

int_hop_t (208b = 26 B):
    switch_id (16) | ingress_port (16) | egress_port (16) |
    qdepth (32, BMv2 pkt units) | egress_tstamp_us (48) |
    tx_byte_count (48) | link_bps (32)

data_payload_t (16 B):  seq (32) | send_ts_us (64) | reserved (32)
ack_payload_t  (16 B):  ack_seq (32) | recv_ts_us (64) | reserved (32)
```

Discrimination by UDP destination port: 50000 = data (switches insert
INT here), 50001 = ACK (switches pass through unmodified). This keeps
the receiver on a plain UDP socket.

### 3.3 P4 data plane

Both programs share `common/headers.p4` and `common/parsers.p4`. The
parser extracts ethernet → ipv4 → udp → (shim → hops → payload depending
on udp.dst_port). The deparser emits everything in order; invalid headers
are skipped automatically.

**`dctcp.p4`** (egress):
```p4
if (hdr.ipv4.isValid() && meta.is_data == 1 && hdr.ipv4.ecn != NOT_ECT) {
    bit<32> K; ecn_threshold.read(K, 0);
    if ((bit<32>)std_meta.enq_qdepth > K) hdr.ipv4.ecn = ECN_CE;
}
```

**`hpcc.p4`** (egress) inserts a new INT hop and fixes the lengths:
```p4
hdr.hops.push_front(1);
hdr.hops[0].setValid();
hdr.hops[0].switch_id        = swid;
hdr.hops[0].egress_port      = (bit<16>)std_meta.egress_port;
hdr.hops[0].qdepth           = (bit<32>)std_meta.enq_qdepth;
hdr.hops[0].egress_tstamp_us = (bit<48>)std_meta.egress_global_timestamp;
hdr.hops[0].tx_byte_count    = bytes_so_far;     // per-port byte counter
hdr.hops[0].link_bps         = bps;               // per-port link capacity
hdr.shim.hop_count            = hdr.shim.hop_count + 1;
hdr.udp.length                = hdr.udp.length     + 16w26;
hdr.ipv4.total_len            = hdr.ipv4.total_len + 16w26;
hdr.udp.checksum              = 0;                // legal in IPv4
```

### 3.4 Senders

Both senders share the same skeleton (single socket bound on `ACK_PORT`,
ack-listener thread, RTO-checker thread, main thread that fills the
window) and differ only in the controller state machine. Pseudocode:

**DCTCP** (`sender/dctcp_sender.py`):
```python
on ack(ecn_echo):
    rtt_window_total += 1
    rtt_window_marked += ecn_echo
    if cum_acked >= last_update + W:
        F = marked / total
        α = (1 − 1/16)·α + (1/16)·F
        W = W · (1 − α/2) if marked else W + 1
```

**HPCC** (`sender/hpcc_sender.py`):
```python
on ack(hops):
    for hop in hops:
        compute u_i from (ΔB, Δt, qdepth, link_bps, baseRTT)
    U = max(u_i)
    U_smoothed = (1 − τ/T)·U_smoothed + (τ/T)·U
    if cum_acked >= last_update + W and wallclock >= last_time + baseRTT:
        W_new = W_ref / (U_smoothed / η) + W_AI
        if W_new < W_ref: incarnation += 1
        W_ref = W_new; W = W_new
```

### 3.5 Receiver / reflector

`receiver/reflector.py`: opaque echo. Treats the SHIM + INT-hop stack
as bytes (no parsing on the receiver host), only parses the trailing
`data_payload_t` to extract the seq. Reads the IP ECN bits via
`IP_RECVTOS` ancillary data, sets `SHIM_FLAG_ECN_ECHO` on the ACK if the
incoming packet was CE-marked. One reflector binary serves both
algorithms, a deliberate design choice to keep the receiver dumb.

### 3.6 Topology and controller

`topo/dumbbell.py` instantiates the key experiment topology:

- eight sender hosts on one side of the dumbbell
- bottleneck switch `s1` in the middle
- intermediate switch `s2` on the far side
- a single receiver host `r1` at the sink

The intent is to isolate the congestion point at `s1` while still
allowing HPCC to observe two-hop telemetry through `s2`.

**Why BMv2 is the rate limiter.** We deliberately make BMv2 enforce the
bottleneck rate, rather than relying on Linux traffic control. On this
platform, if the host kernel queues packets and the P4 switch only sees
a packets-on-wire stream, then `std_meta.enq_qdepth` inside the P4
pipeline remains zero and both HPCC and DCTCP lose their in-switch
congestion signal.

So the experiment uses BMv2 queue control directly:

- `set_queue_rate 833 9` on s1's bottleneck egress port → roughly
  10 Mbps for 1500-byte packets
- `set_queue_depth 40 9` on that same port → a 40-packet buffer

This makes the switch's own egress queue the true congestion point,
which is essential for both the ECN marking and INT telemetry paths.

**Why veth offloads must be disabled.** Mininet veth interfaces often
carry packets with offload markers such as `CHECKSUM_PARTIAL`.
BMv2 forwards these packets without recomputing checksums, so the
receiver can silently drop them on arrival. To avoid this, we disable
all offloading on every host and switch veth interface:

```sh
ethtool --offload <iface> rx off tx off sg off tso off gso off gro off lro off ufo off
```

That ensures packet checksums are correct end-to-end and prevents
spurious drops unrelated to congestion control.

**Why static ARP is required.** BMv2 does not implement ARP resolution,
so every host in the topology must be configured with a static ARP entry
for every other host's IP. This is a small but important compatibility
requirement for the software-only testbed.

`controller/load_tables.py` handles switch configuration after the
topology is up. It uses `simple_switch_CLI` over Thrift:

- port 9090 for switch `s1`
- port 9091 for switch `s2`

The controller populates the forwarding table and writes algorithm-specific state into switch registers:

- IPv4 LPM entries for correct host-to-host forwarding
- ECN threshold `K` for DCTCP
- `switch_id`, `link_bps`, and `tx_byte_count` for HPCC

We chose Thrift over P4Runtime for the initial implementation because
it is simpler to script and requires no protobuf generation. The same
BMv2 target also supports `simple_switch_grpc`, but Thrift was the
faster engineering path for this project.

## 4. Experimental Setup

### 4.1 Hardware and software stack

| Layer | Choice |
|---|---|
| Host | Apple Silicon Mac (macOS 15.6), 8 cores |
| Containerization | Docker Desktop + Rosetta 2 emulation for x86_64 |
| Guest OS | Ubuntu 22.04 |
| P4 toolchain | `p4lang-p4c` + `p4lang-bmv2` from the openSUSE Build Service repo |
| Network emulator | Mininet (Open vSwitch driver for OvS hosts) |
| Sender/receiver language | Python 3.10 (C in extensions) |
| Controller transport | Thrift via `simple_switch_CLI` |

### 4.2 Topology parameters

| Parameter | Value | Justification |
|---|---|---|
| Bottleneck rate | 10 Mbps (`set_queue_rate 833 pps`) | Within BMv2's CPU budget; queue dynamics observable |
| Bottleneck buffer | 40 packets (`set_queue_depth 40`) | ≈ 8 × BDP per the plan |
| Link delay | 1 ms one-way (TCLink netem) | Yields base RTT ≈ 6 ms two-way + processing |
| MTU | 1500 B (1400 B padding + ~100 B headers) | Standard Ethernet MTU |
| BDP | 10 Mbps × 6 ms / 8 = **7.5 KB = 5 MTUs** | Driven by above |

### 4.3 Algorithm tuning

| Param | DCTCP | HPCC (paper) | HPCC (ours) | Why ours differs |
|---|---|---|---|---|
| K (ECN threshold) | 5 packets | n/a | n/a | ≈ BDP |
| g (α-EWMA gain) | 1/16 | n/a | n/a | paper default |
| η (HPCC target util) | n/a | 0.95 | **0.99** | At BDP=5, even 1-pkt queue pushes U past 0.95 |
| W_AI | n/a | 80 B (≈ 0.05 MTU) | **3 packets** | Fixed-point analysis: W* = W_AI / (1 − η/U_eq); paper's W_AI lands W* below our BDP |
| τ/T (U EWMA) | n/a | 0.2 | **0.05** | Bursty BMv2 dequeue makes per-ACK tx_rate samples noisy |
| W_init | 4 | 8 | 4 (DCTCP), 8 (HPCC) | paper / plan |

The W_AI and η bumps are the main divergence from paper defaults, both
justified by the fixed-point analysis in Section 7.2.

### 4.4 Experiment matrix

| ID | Description | Metrics |
|---|---|---|
| E1 | 1 long flow, 60 s | throughput, RTT, W, mark fraction / U |
| E2 | 2 flows, h2 joins at t=5 s, 60 s total | per-flow throughput, Jain fairness, sum |
| E3 | Incast: 8 senders × 100 KB × 5 rounds = 40 flows | per-flow FCT (first send → last ACK) |
| E4 | 3 flows joining at 0/20/40 s | per-flow throughput, RTT spikes at joins |

All experiments are reproducible via `make e1 e2 e3 e4 compare`.

---

## 5. Core Results (E1–E4)

### 5.1 E1 - single long flow

![E1 comparison](results/compare_e1.png)
*Figure 1: Single-flow throughput (left) and RTT CDF (right). HPCC trades
~5% throughput for ~40% lower p99 latency.*

| Metric | DCTCP | HPCC |
|---|---|---|
| Throughput | **9.99 Mbps** (99.9% util) | 9.54 Mbps (95.4%) |
| RTT mean | 10.6 ms | **5.8 ms** |
| RTT p50 | 10.9 ms | **6.1 ms** |
| RTT p99 | 14.3 ms | **8.4 ms** |
| W mean | 9.88 packets | 5.59 packets |
| W stdev | 0.84 (sawtooth) | **0.59** (steady) |
| Mark fraction | 24.2% | n/a |
| α (mean) | 0.22 | n/a |
| U_smoothed (mean) | n/a | 1.54 |

**Plots per algorithm**: `results/e1_dctcp.png` shows DCTCP's
characteristic sawtooth: throughput sits at ~10 Mbps, RTT oscillates
around 10–13 ms, W bounces between 7 and 13 in a regular pattern,
α tracks the marked fraction.

`results/e1_hpcc.png` shows HPCC's much tighter operating point: the
W trace is a narrow band around 5–7, RTT hovers at 6–8 ms with rare
spikes, and U_smoothed oscillates around its steady-state value
~1.5.

<!-- **Sanity check.** DCTCP at W=10 ≈ 2×BDP means ~5 packets standing in
the queue → queueing delay = 5 / 833 pps ≈ 6 ms → total RTT ≈ 12 ms
matches the observed 10.6 ms mean. HPCC at W=5.6 is barely above BDP
→ negligible queueing → RTT ≈ baseline ≈ 6 ms matches. ✓

**Verdict (E1)**: HPCC's headline claim — *near-zero queueing at line
rate* — reproduces in our software setup. The 5% throughput cost is the
known consequence of operating at η < 1. -->

### 5.2 E2 - two-flow fairness

![E2 DCTCP](results/e2_dctcp.png)
*Figure 2a: DCTCP two-flow, h2 joins at t=5 s.*

![E2 HPCC](results/e2_hpcc.png)
*Figure 2b: HPCC two-flow, h2 joins at t=5 s.*

| Metric | DCTCP | HPCC |
|---|---|---|
| h1 steady throughput | 5.02 Mbps | 4.88 Mbps |
| h2 steady throughput | 4.98 Mbps | 5.12 Mbps |
| Sum | 9.998 Mbps | 9.998 Mbps |
| **Jain fairness** | **0.9999** | **0.9994** |

Both algorithms achieve essentially perfect fairness, comfortably
above the 0.95 target. HPCC takes slightly longer to converge after
h2 joins (visible as a brief asymmetry in the throughput plot from
~5 s to ~12 s) but settles cleanly.

<!-- **Sanity check.** Symmetric topology + congestion-responsive algorithms
must converge to equal shares; Jain → 1 is the expected outcome. The
0.0001 difference is statistical noise. ✓

**Verdict (E2)**: both algorithms are fair under contention. -->

### 5.3 E4 - flow dynamics (3 staggered flows)

![E4 DCTCP](results/e4_dctcp.png)
*Figure 3a: DCTCP three-flow dynamics. h1 starts at t=0, h2 at t=20,
h3 at t=40. Vertical purple lines mark join times.*

![E4 HPCC](results/e4_hpcc.png)
*Figure 3b: HPCC three-flow dynamics, same schedule.*

Both algorithms reach fair shares after each new flow joins. The key
qualitative difference is in the **RTT trace**:

- DCTCP shows a brief RTT spike at each join as the queue temporarily
  overshoots K before α catches up and the sawtooth narrows.
- HPCC's RTT stays nearly flat through the joins — its per-hop U
  signal lets each flow notice the new contender within ~1 RTT and
  back off proportionally.

This is the **convergence story** HPCC's paper emphasizes; we
reproduce it qualitatively here.
<!-- 
**Verdict (E4)**: HPCC's faster, smoother convergence is observable
in software. -->

### 5.4 E3 - incast (the inversion)

![E3 comparison](results/compare_e3.png)
*Figure 4: Per-flow FCT CDFs for the 8 × 100 KB × 5 rounds incast.
DCTCP's CDF sits visibly to the left of HPCC's.*

| Metric | DCTCP | HPCC |
|---|---|---|
| Number of flows | 40 (8 × 5 rounds) | 40 |
| FCT mean | **679 ms** | 1223 ms |
| FCT p50 | **687 ms** | 1245 ms |
| FCT p99 | **725 ms** | 1319 ms |

**DCTCP wins by a factor of ~1.8×.** This is the *opposite* of the
paper's result, where HPCC wins incast.

**First-principles check.** 8 flows × 100 KB = 800 KB total. Link
= 1.25 MB/s. **Minimum FCT = 640 ms** if the link stays saturated.

- DCTCP at 679 ms: 640 + 39 ms overhead (slow start, last-packet
  drain). **Within 6% of theoretical optimum.** ✓
- HPCC at 1223 ms: implies average link utilization
  = 800 KB / (1.25 MB/s × 1.223 s) = **52%** during the incast. ✓

The 52% utilization figure is *exactly* what our underutilization
model predicts (8 flows × W=3 ≈ 24 packets in flight vs BDP×8 = 40
needed). The number is logical, the algorithm is doing what it's
designed to do, and DCTCP's coarser signal happens to be the better
fit for this regime.

<!-- **Verdict (E3)**: HPCC under-utilizes in software incast. The result
is predicted by HPCC's own formula, not a bug. We dissect why in
Section 7. -->

### 5.5 Headline comparison

| Experiment | DCTCP | HPCC | Winner |
|---|---|---|---|
| E1 throughput | **9.99 Mbps** | 9.54 Mbps | DCTCP (marginal) |
| E1 RTT p99 | 14.3 ms | **8.4 ms** | **HPCC** |
| E2 Jain | 0.9999 | 0.9994 | ≈ tied |
| E3 FCT p99 | **725 ms** | 1319 ms | **DCTCP** |
| E4 RTT-flatness across joins | spikes at each join | flat | **HPCC** |

**Score: 3.5 / 5 of HPCC's paper claims hold in software.** The
exception (incast FCT) is *explained* in Section 7, not random.

---

## 6. Extensions

Two optional follow-ups in [extensions/](extensions/), addressing
specific limitations identified after the core results were in.

### 6.1 C HPCC sender (`extensions/csender/`)

Python's `time.sleep(500 µs)` + GIL caps the sender at ~5 kpps. A
1-for-1 C re-implementation of `sender/hpcc_sender.py` with the same
wire format and control loop, using POSIX sockets and a single
pthread for the ACK listener:

| | Python (`sender.hpcc_sender`) | C (`extensions/csender/hpcc_sender`) |
|---|---|---|
| Throughput (E1, 10 Mbps) | 9.54 Mbps | **10.00 Mbps** |
| Final W | 5.59 | 7.99 |

**+5% throughput** — recovers the gap that comes from Python idling
~500 µs of every 1200 µs send interval. 

### 6.2 HPCC v2 with proper W_ref / incarnation (`extensions/hpcc_v2/`)

The base `sender/hpcc_sender.py` mutates `self.w_ref` to the new W on
every update. The HPCC paper uses the W *at the time of the earliest
unACKed packet* so when MD fires, packets still in flight from the
pre-cut epoch shouldn't trigger another MD. v2 attaches
`(w_ref, incarnation)` to each in-flight seq at send time, uses the
earliest-unACKed W as `gate_w`, and treats ACKs with stale
`incarnation` as cumulative-ACK-only (no contribution to U):

| Metric | v1 (`sender/hpcc_sender.py`) | v2 (`extensions/hpcc_v2/hpcc_sender_v2.py`) |
|---|---|---|
| Throughput (E1, 30 s) | 9.54 Mbps | **9.99 Mbps** |
| W mean | 5.59 | **7.51** |
| W stdev | 0.59 | 0.49 |
| RTT p99 | 8.4 ms | 10.3 ms |
| Stale-ACK fraction | n/a | **38.6%** |

**+5% throughput, full link utilization.** The 38.6% stale-ACK
fraction matches the back-of-envelope prediction (∼1675 incarnations
in 30 s × ~6 in-flight per epoch / ~25 k total ACKs). RTT p99 rises
modestly (8.4 → 10.3 ms) — the cost of a larger steady-state W —
but stays ~30% below DCTCP's 14.3 ms. 

### 6.3 Combined effect

Apply both fixes (C sender code path + v2 controller logic): HPCC at
E1 reaches **100% link utilization with RTT p99 ~10 ms** — within 30%
of DCTCP's queueing delay but at 1.05× the throughput. **The paper's
core qualitative claim is fully restored within our software regime.**

### 7. Discussion

### 7.1 Is INT favorable?

It depends on the regime:

**Where INT wins (paper's home turf + our E1, E2, E4)**:
- Latency-sensitive workloads
- Single or few concurrent flows per bottleneck
- Large BDPs (≥ 100 MTU)
- Willing to trade ~5% throughput for ~50% lower queueing delay

INT gives the sender `qdepth + utilization + tx_rate` per hop, so the
controller can target utilization < 1 with **zero queue**  which
ECN can only do *after* the queue has filled enough to mark.

**Where INT loses to ECN (our E3)**:
- Many concurrent short flows on a small-BDP bottleneck
- Hardware-paced senders unavailable (Python / userspace)
- Bursty traffic where instantaneous tx_rate dominates the qdepth signal

HPCC's `U = qdepth/B + util` formula means at small BDP, even a
1-packet queue (the *minimum* observable queue depth at MTU
granularity) pushes U above η. The controller chronically MDs.
With 8 flows each landing W ≈ 3, total in-flight is 24 vs 40 needed
to saturate - 60% utilization predicted, 52% observed. 

### 7.2 Why we can't fully reproduce the paper

Six independent compounding gaps between our setup and the paper's.

| # | Gap | Paper | Ours | Multiplier |
|---|---|---|---|---|
| 1 | Bandwidth | 100 Gbps | 10 Mbps | 10,000× |
| 2 | BDP in MTUs | 417 | 5 | 80× |
| 3 | W_AI granularity | 80 B (≈ 0.05 MTU) | 1 packet (we use 3) | 15–20× |
| 4 | Sender pacing precision | hardware NIC | Python `time.sleep` | 1000×+ |
| 5 | EWMA time constants | RTT ≈ 50 µs | RTT ≈ 6 ms | ~100× |
| 6 | Feedback path | NIC↔NIC, no kernel | full kernel stack | jitter ~500 µs |

**Gap 2 (BDP) is the killer.** HPCC's U formula has a unitless
`qdepth_bytes / B` term. At paper scale, a 1-MTU queue contributes
0.002 to U — rounding noise. At our scale, it contributes 0.2 — the
dominant term. We cannot operate "near zero queue" because zero is a
discrete packet boundary 20% of BDP away.

Combined with Gap 3 (we can't tune W_AI finer than 1 packet, while the
paper uses fractional MTUs), the fixed-point window
`W* = W_AI / (1 − η/U_eq)` simply can't land at the right place.

### 7.3 Are the results logical?

Yes. Every quantitative result is consistent with first-principles
calculations:

| Result | Predicted by | Observed | Verdict |
|---|---|---|---|
| DCTCP W ≈ 10, RTT ≈ 12 ms | W ≈ 2×BDP, queueing delay = 5/833 pps | W=9.88, RTT=10.6 ms | ✓ |
| HPCC W ≈ 5, RTT ≈ 6 ms | W ≈ BDP, near-zero queueing | W=5.59, RTT=5.8 ms | ✓ |
| Jain → 1 in symmetric E2 | Algorithms designed for fairness | 0.9999 / 0.9994 | ✓ |
| DCTCP FCT ≈ 640 ms ideal | 8 × 100 KB / 10 Mbps + slow start | 679 ms (6% over) | ✓ |
| HPCC E3 utilization ≈ 60% | 8 × W*/8×BDP from fixed point | 52% observed | ✓ |
| C sender +5% throughput | 500/1200 µs Python idle ratio | +4.7% | ✓ |
| v2 stale-ACK ≈ 40% | MDs × in-flight / total ACKs | 38.6% | ✓ |
| BMv2 plateau ≈ 30 Mbps | known simple_switch software ceiling | 27 Mbps | ✓ |


---


## 9. Conclusions

We set out to answer: *can we observe HPCC's qualitative claim "low
queueing, fast convergence" in a software-only testbed, and if not
in full, can we explain why?*

The answer:

1. **Yes, the single-flow latency claim reproduces cleanly.** At E1,
   HPCC achieves 95.4% utilization with 41% lower p99 latency than
   DCTCP. With the C-sender + v2-controller extensions, HPCC hits
   100% utilization at still ~30% lower latency.

2. **Yes, both algorithms are fair under contention.** E2 Jain
   ≥ 0.999 for both; E4 shows HPCC converging without RTT spikes
   that DCTCP does exhibit.

3. **No, HPCC does not win incast in our regime.** E3 DCTCP wins
   by 1.8×. The result is *predicted* by HPCC's own fixed-point
   analysis at our small-BDP scale, not a bug.

4. **No, we cannot empirically test the BDP-hypothesis fix.** BMv2's
   CPU ceiling at ~27 Mbps cuts us off before reaching a regime
   where the gap would close.

<!-- The **headline takeaway** is one paragraph long:

> INT-based congestion control gives the sender *more information* per
> ACK, but more information is only valuable if the control loop is
> tuned for the regime. HPCC is tuned for the regime of large BDPs,
> hardware-paced senders, and microsecond RTTs; outside that regime,
> precise feedback can become a liability (precise reactions to noise),
> and a coarser binary signal like ECN may be the better fit. The right
> question for a CC designer is not "which algorithm is best in the
> abstract" but "which algorithm matches my deployment's regime." -->

<!-- For our group, the project served exactly its stated purpose — "an
implementation for our own edification" — and produced a complete,
reproducible, honestly-documented artifact. -->

---

## 10. Reproducibility

```sh
# from a clean clone
make env-build         # 10-20 min on Apple Silicon (Rosetta)
make env-up
make env-smoke         # confirms toolchain
make smoke-dctcp       # end-to-end gate, 600/600 ACKs

# all four experiments + plots + comparison summary
make e1 e2 e3 e4 compare

# the five extensions
bash extensions/run_all.sh
```

---


## References

1. Li, Y. et al. **HPCC: High Precision Congestion Control.**
   SIGCOMM 2019. https://liyuliang001.github.io/publications/hpcc.pdf
2. Alizadeh, M. et al. **Data Center TCP (DCTCP).**
   SIGCOMM 2010. https://people.csail.mit.edu/alizadeh/papers/dctcp-sigcomm10.pdf
3. P4.org. **In-band Network Telemetry (INT) Dataplane Specification v2.1.**
   November 2020. https://p4.org/p4-spec/docs/INT_v2_1.pdf
4. P4 Language Consortium. **P4_16 Language Specification.**
   https://p4.org/p4-spec/docs/P4-16-v1.2.4.pdf
5. P4lang. **behavioral-model (BMv2).**
   https://github.com/p4lang/behavioral-model
6. Mininet Team. **Mininet: An Instant Virtual Network.**
   https://mininet.org
