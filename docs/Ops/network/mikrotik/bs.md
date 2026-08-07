# Dual WAN Active-Passive Failover — TCI Fiber + Irancell TD-LTE

Build runbook for a second MikroTik router: TCI fiber as primary, Irancell TD-LTE as
backup, with automatic failover **and** automatic failback.

Adapted from [active-passive-ha.md](active-passive-ha.md), which documents the same
design on a hAP ax³ with a ZiTel TD-LTE backup. Read that one for the reasoning behind
each mechanism — this file is the executable sequence.

## Differences from the reference build

| | Reference build | This build |
| --- | --- | --- |
| WAN2 uplink | ZiTel, `192.168.0.1` | Irancell — **verify, never assume** |
| LAN subnet | `192.168.8.0/24` | **`192.168.20.0/24`** |
| WAN2 naming | `*-ZiTel` | `*-Irancell` |
| Connection-flush match | plain substring | **escaped-dot regex** (see Step 8) |
| Router model | hAP ax³ | unknown — determined in Step 0 |

### Why `192.168.20.0/24` and not `192.168.8.0/24`

Irancell distributes many **Huawei** LTE CPEs (B310 / B315 / B525 / B535) whose
default LAN is **`192.168.8.1`** — identical to the reference build's LAN. Reusing it
would overlap the modem's own subnet and break routing in a way no failover config can
repair.

Other Irancell units are **ZTE** on `192.168.1.1`, which collides with nothing but does
break the connection-flush pattern if written as a plain substring.

`192.168.20.0/24` avoids both. If you choose differently, adjust every command below.

## Placeholders

Fill these in from Step 0 before running anything.

| Placeholder | Meaning |
| --- | --- |
| `<TCI-GW>` | TCI fiber modem gateway (typically `192.168.100.1`) |
| `<IRANCELL-GW>` | Irancell modem gateway (`192.168.1.1` or `192.168.8.1`) |
| `<IRANCELL-SSID>` | Irancell 2.4 GHz SSID, **exactly** as the scan reports it |
| `<IRANCELL-PASS>` | Irancell WiFi passphrase |
| `<WAN2-IF>` | the **2.4 GHz** radio — station uplink |
| `<AP-IF>` | the **5 GHz** radio — client AP |
| `<AP-SSID>` / `<AP-PASS>` | client WiFi name and passphrase |

---

## Step 0 — Discovery

Run before changing anything.

```routeros
/system/resource/print
/interface/ethernet/print
/interface/wifi/radio/print detail
```

Record the board name, RouterOS version, and above all the **`bands=` field per
radio**.

> On the reference hAP ax³, `wifi1` was **5 GHz** and `wifi2` was **2.4 GHz** — the
> reverse of the common assumption. **Do not assume this holds on another model.**
> Radio 0 reported `5ghz-a/n/ac/ax`; radio 1 reported `2ghz-g/n/ax`. Assign
> `<WAN2-IF>` and `<AP-IF>` from what the output actually says.

Then, from a laptop plugged into each modem in turn:

```bash
ip route | grep default
```

Record `<TCI-GW>` and `<IRANCELL-GW>`, then **confirm all three subnets differ** — both
modems and the planned `192.168.20.0/24`. Overlapping subnets are the one failure that
cannot be worked around later.

---

## Step 1 — Clean reset

```routeros
/export file=pre-dualwan
/system/reset-configuration no-defaults=yes skip-backup=no
```

Before running it:

- Move the laptop to **ether2–ether5**. `ether1` becomes the fiber WAN and leaves the
  bridge.
- Have **WinBox** ready. A `no-defaults` reset leaves no IP, so reconnect via
  **Neighbors → click the MAC address**, user `admin`, blank password. MAC-telnet and
  SSH will not work; this is WinBox-only.
- Leave the fiber **unplugged** until Step 4 — the firewall lands first.

---

## Step 2 — LAN bridge, addressing, DHCP

```routeros
/system/identity/set name=hAP-friend
/user/set admin password="CHANGE-ME"

/interface/bridge/add name=bridge-lan comment="LAN"

/interface/bridge/port
add bridge=bridge-lan interface=ether2
add bridge=bridge-lan interface=ether3
add bridge=bridge-lan interface=ether4
add bridge=bridge-lan interface=ether5

/ip/address/add address=192.168.20.1/24 interface=bridge-lan comment="LAN gateway"

/ip/pool/add name=pool-lan ranges=192.168.20.10-192.168.20.254
/ip/dhcp-server/add name=dhcp-lan interface=bridge-lan address-pool=pool-lan \
    lease-time=1h disabled=no
/ip/dhcp-server/network/add address=192.168.20.0/24 gateway=192.168.20.1 \
    dns-server=192.168.20.1 comment="clients resolve via router"

/ip/dns/set servers=1.1.1.1,9.9.9.9 allow-remote-requests=yes
```

`ether1` is deliberately **not** a bridge port — it is WAN1.

DNS forwarders must not be `8.8.8.8` or `8.8.4.4`; both are pinned to specific WANs in
Step 6, and a forwarder on a pinned address dies whenever that WAN does. Clients get
`192.168.20.1` so nothing on the LAN depends on a probe address.

**Verify:**

```routeros
/ip/address/print
/interface/bridge/port/print
/ip/dhcp-server/print
```

Renew the laptop's lease, then SSH to `192.168.20.1` and drop WinBox.

---

## Step 3 — Interface lists, NAT, firewall

All of this lands **before** any WAN is connected, so the router is never exposed.

```routeros
/interface/list/add name=WAN comment="uplinks"
/interface/list/add name=LAN comment="trusted"

/interface/list/member
add list=LAN interface=bridge-lan
add list=WAN interface=ether1 comment="WAN1 TCI fiber"

/ip/firewall/nat
add chain=srcnat out-interface-list=WAN action=masquerade comment="NAT out any WAN"

/ip/firewall/filter
add chain=input action=accept connection-state=established,related,untracked \
    comment="accept established,related,untracked"
add chain=input action=drop connection-state=invalid comment="drop invalid"
add chain=input action=accept protocol=icmp comment="accept ICMP"
add chain=input action=accept dst-address=127.0.0.1 comment="accept loopback"
add chain=input action=drop in-interface-list=!LAN comment="drop everything not from LAN"

add chain=forward action=accept connection-state=established,related,untracked \
    comment="accept established,related,untracked"
add chain=forward action=drop connection-state=invalid comment="drop invalid"
add chain=forward action=drop connection-state=new connection-nat-state=!dstnat \
    in-interface-list=WAN comment="drop new from WAN not dstnat"
add chain=forward action=accept in-interface-list=LAN out-interface-list=WAN \
    comment="LAN to WAN"
add chain=forward action=drop comment="drop everything else"
```

Everything references the **lists**, so adding WAN2 in Step 5 needs no rule changes.

The input catch-all matches `!LAN` rather than `WAN`, so interfaces that do not exist
yet are denied by default. No `output` rules — RouterOS defaults that chain to accept.

**Fasttrack is deliberately omitted.** Fasttracked connections bypass the routing
decision, which is precisely what breaks distance-based failover — traffic keeps riding
the dead link until conntrack expires.

### Management hardening

```routeros
/ip/neighbor/discovery-settings/set discover-interface-list=LAN
/tool/mac-server/set allowed-interface-list=LAN
/tool/mac-server/mac-winbox/set allowed-interface-list=LAN
/ip/service/set ssh address=192.168.20.0/24
/ip/service/set winbox address=192.168.20.0/24
/ip/service/disable telnet,ftp,api,api-ssl
```

---

## Step 4 — WAN1: TCI fiber on ether1

```routeros
/ip/dhcp-client/add interface=ether1 add-default-route=no use-peer-dns=no \
    use-peer-ntp=no disabled=no comment="WAN1 TCI fiber"
```

`add-default-route=no` is **required** — netwatch cannot disable a dynamically added
route, so both default routes must be static.

Plug the fiber into ether1, then:

```routeros
/ip/dhcp-client/print detail
```

Expect `status=bound` with `gateway=<TCI-GW>`.

**If it stays `searching...`** — this happened on the reference build:

```routeros
/ip/firewall/filter/add chain=input action=accept protocol=udp dst-port=68 \
    in-interface-list=WAN place-before=4 comment="DHCP client replies"
```

Only add it if the lease genuinely fails; it opens a port that is otherwise closed.

---

## Step 5 — WAN2: Irancell station on the 2.4 GHz radio

Set station mode and enable in **one** command. Enabling first would briefly broadcast
an unsecured AP, because a freshly reset radio defaults to `ap` mode.

```routeros
/interface/wifi/set <WAN2-IF> configuration.mode=station disabled=no
```

Scan before configuring:

```routeros
/interface/wifi/scan <WAN2-IF> duration=10
```

Read the SSID **verbatim** — on the reference build the real SSID was `_mq8_2.4_`, not
what had been typed from memory. Also check signal: better than **-70 dBm**, or the
link will flap and cause false failovers. The reference build measured -57 dBm.

If Irancell publishes one SSID across both bands (band steering), the station may latch
onto 5 GHz. Either rename the 2.4 GHz network or lock the station by BSSID.

```routeros
/interface/wifi/set <WAN2-IF> configuration.ssid="<IRANCELL-SSID>" \
    security.authentication-types=wpa2-psk security.passphrase="<IRANCELL-PASS>"
```

Confirm association — expect `state: authorized` and the modem's BSSID as `ap-address`:

```routeros
/interface/wifi/monitor <WAN2-IF> once
```

Join the WAN list and add the DHCP client:

```routeros
/interface/list/member/add list=WAN interface=<WAN2-IF> comment="WAN2 Irancell"

/ip/dhcp-client/add interface=<WAN2-IF> add-default-route=no use-peer-dns=no \
    use-peer-ntp=no disabled=no comment="WAN2 Irancell"
```

---

## Step 6 — Routes: defaults, probes, blackholes

```routeros
# default routes
/ip/route/add dst-address=0.0.0.0/0 gateway=<TCI-GW> distance=1 \
    comment="WAN1-TCI-default"
/ip/route/add dst-address=0.0.0.0/0 gateway=<IRANCELL-GW> distance=2 \
    comment="WAN2-Irancell-default"

# pinned probe routes - never disabled
/ip/route/add dst-address=8.8.8.8/32 gateway=<TCI-GW> comment="probe-WAN1-TCI"
/ip/route/add dst-address=8.8.4.4/32 gateway=<IRANCELL-GW> comment="probe-WAN2-Irancell"

# blackhole backstops - MANDATORY, see Traps
/ip/route/add dst-address=8.8.8.8/32 distance=250 comment="probe-WAN1-blackhole" blackhole
/ip/route/add dst-address=8.8.4.4/32 distance=250 comment="probe-WAN2-blackhole" blackhole
```

`blackhole` is a **valueless flag** in RouterOS 7.23. Both `type=blackhole` and
`blackhole=yes` are rejected; place it last with no value.

Route **comments are load-bearing** — the netwatch scripts locate routes by comment
string.

### Validate the WAN2 probe before building on it

```routeros
/tool/traceroute 8.8.4.4 count=1
```

Hop 0 must be `<IRANCELL-GW>`. Then let netwatch run in Step 9 and confirm the entry
reports `up`.

> On the reference build the original WAN2 probe `1.0.0.1` answered **10/10 manual
> pings at 0% loss** while netwatch scored **27 of 27 tests as failed**. Cloudflare
> deprioritises ICMP and it did not survive netwatch's probe pattern through CGNAT.
> If `8.8.4.4` misbehaves over Irancell, try `9.9.9.9` and repoint the probe and
> blackhole routes to match.

---

## Step 7 — Client AP on the 5 GHz radio

```routeros
/interface/wifi/set <AP-IF> configuration.mode=ap configuration.ssid="<AP-SSID>" \
    security.authentication-types=wpa2-psk,wpa3-psk \
    security.passphrase="<AP-PASS>" \
    channel.band=5ghz-ax channel.width=20/40/80mhz disabled=no

/interface/wifi/set <AP-IF> channel.frequency=5180

/interface/bridge/port/add bridge=bridge-lan interface=<AP-IF> comment="5GHz AP"
```

**Pin a non-DFS channel** — `5180`, `5200`, `5220`, or `5240`. Left on auto, the
reference build selected `5500`, a DFS channel (trailing `D` in the channel list) which
requires a radar availability check, must be vacated on radar detection, and is
discovered slowly or not at all by many clients.

`wpa2-psk,wpa3-psk` is WPA2/WPA3 transition mode; drop `wpa3-psk` if an older device
refuses to associate.

The country defaults to `Latvia` and governs legal channels and transmit power. Find
the accepted spelling with tab completion — plain `Iran` is rejected:

```routeros
/interface/wifi/set <AP-IF> configuration.country=ir<TAB>
```

---

## Step 8 — Failover scripts

**The regex differs from the reference build and this matters.**

Plain substring matching is unsafe here. If Irancell is `192.168.1.0/24`, the pattern
`"192.168.1"` also matches `192.168.100.46`, and an unescaped `.` is a regex wildcard
that happily matches the `0`. Escaping the dots makes `192\.168\.1\.` fail to match
`192.168.100.46`, which is the behaviour we need.

```routeros
/system/script/add name=wan1-down policy=read,write,test source={
    :log warning "WAN1 TCI DOWN - failing over to Irancell";
    /ip route disable [find comment="WAN1-TCI-default"];
    /ip firewall connection remove [find where reply-dst-address~"192\\.168\\.100\\."];
}

/system/script/add name=wan1-up policy=read,write,test source={
    :log info "WAN1 TCI UP - failing back from Irancell";
    /ip route enable [find comment="WAN1-TCI-default"];
    /ip firewall connection remove [find where reply-dst-address~"192\\.168\\.1\\."];
}

/system/script/add name=wan2-down policy=read,write,test source={
    :log warning "WAN2 Irancell DOWN - no backup uplink available";
}

/system/script/add name=wan2-up policy=read,write,test source={
    :log info "WAN2 Irancell UP - backup uplink ready";
}
```

**Adjust both patterns to the actual modem subnets.** The `wan1-down` pattern must
match the **fiber** subnet; the `wan1-up` pattern must match the **Irancell** subnet.

Keep the flush **scoped**. A blanket `remove [find]` wipes the entire connection table
including the SSH session to the router, disconnecting you on every failover.

### Test by hand before wiring netwatch

```routeros
/system/script/run wan1-down
/ip/route/print
```

Expect `WAN1-TCI-default` flagged `Xs` and `WAN2-Irancell-default` promoted to `As`.
Confirm internet still works from a client, then:

```routeros
/system/script/run wan1-up
```

---

## Step 9 — Netwatch

```routeros
/tool/netwatch/add name="WAN1-TCI" host=8.8.8.8 type=icmp interval=10s timeout=2s \
    packet-count=10 packet-interval=500ms thr-loss-percent=100 \
    down-script="/system script run wan1-down" \
    up-script="/system script run wan1-up" \
    comment="TCI fiber health" disabled=no

/tool/netwatch/add name="WAN2-Irancell" host=8.8.4.4 type=icmp interval=10s timeout=2s \
    packet-count=10 packet-interval=500ms thr-loss-percent=100 \
    down-script="/system script run wan2-down" \
    up-script="/system script run wan2-up" \
    comment="Irancell health (log only)" disabled=no
```

**Named scripts only.** Inline `down-script=":log warning \"...\""` with escaped quotes
corrupted the entry on the reference build, leaving a stray `test-script=""` that made
it report `down` permanently regardless of probe results.

Scripts are referenced as `/system script run <name>` — netwatch's script fields hold
code, not references.

The `WAN2-Irancell` monitor **only logs** and changes no routes: Irancell is already
the lowest-priority path with nothing to demote it to. Its value is telling you the
backup has silently died before you need it.

Those thresholds are **anti-flap tuning, not cosmetics**. Netwatch defaults produced
three false failovers in seven minutes on the reference build — and the backup monitor
flapped even with all thresholds stripped and no scripts attached, proving the links
themselves have ordinary transient loss. Each test now spans ~5 s across 10 packets and
fails only at 100% loss. Cost: ~15–20 s detection instead of ~10 s.

**Verify** both entries reach `up` and that their `since` timestamps stay steady across
several prints:

```routeros
/tool/netwatch/print
```

---

## Step 10 — NTP, testing, backup

### NTP

```routeros
/system/ntp/client/set enabled=yes servers=0.pool.ntp.org,1.pool.ntp.org
/system/clock/set time-zone-name=Asia/Tehran
```

Both DHCP clients run `use-peer-ntp=no`, so nothing else sets the clock. Without this
the log timestamps drift and outage postmortems are worthless.

### Test A — simulated uplink loss

Blackholes only the probe. Cable stays up, lease intact, modem healthy — the exact
failure mode link-level detection cannot see.

```routeros
/ip/firewall/filter/add chain=output action=drop dst-address=8.8.8.8 \
    out-interface=ether1 place-before=0 comment="TEST fiber loss"

# wait 30s, check /ip/route/print, then remove
/ip/firewall/filter/remove [find comment="TEST fiber loss"]
```

Reference build result: down → failover → up → failback in **18 seconds**.

### Test B — real modem power-cycle

1. Power off the TCI modem
2. Confirm traffic moves to Irancell (~15 s)
3. Power the modem back on and **do nothing**
4. Failback occurs automatically

> **Wait 3–5 minutes before judging failback.** A fiber ONT cold boot must complete
> link training, DHCP, and upstream PPPoE before it passes traffic. Netwatch reacts
> within ~15 s of the fiber *genuinely working*, not of it being powered on. The
> reference build went down at 22:37:22 and recovered automatically at 22:42:00 —
> concluding it was broken after 60 seconds would have been wrong.

### Backup

```routeros
/export file=dualwan-final
/system/backup/save name=dualwan-final
```

```bash
scp admin@192.168.20.1:dualwan-final.rsc ~/
```

Store it off the device — a reset destroys it.

---

## Operations

### Which uplink is active?

```routeros
/ip/route/print where dst-address=0.0.0.0/0
```

| Flags | Gateway | Meaning |
| --- | --- | --- |
| `As` | `<TCI-GW>` | TCI fiber carrying traffic (normal) |
| `As` | `<IRANCELL-GW>` | Irancell carrying traffic (failed over) |
| `Xs` | `<TCI-GW>` | fiber disabled by `wan1-down` — it is down |
| `s` | `<IRANCELL-GW>` | Irancell idle in standby |

Only one route ever carries `A`.

### Uplink health

```routeros
/tool/netwatch/print
```

`WAN1-TCI` down while `WAN2-Irancell` is up means you are running on the backup with no
further fallback.

### Definitive path check

```routeros
/tool/traceroute 1.1.1.1 count=1
```

Hop 0 is the gateway actually in use. **Do not test with `8.8.8.8` or `8.8.4.4`** —
both are pinned and always report their own WAN regardless of which is active.

### Failover history

```routeros
/log/print where message~"WAN1"
```

---

## Traps

Carried over from the reference build. None are recoverable from a config export.

### 1. Blackhole routes are mandatory

Without them, powering off a modem deactivates that WAN's pinned probe route, so
netwatch's pings fall through to `0.0.0.0/0` and answer **over the other WAN**.
Netwatch reports the dead link as `up` for the whole outage.

Traffic still moves to the backup by link-level failover, but no `down` is recorded —
and with no `down` there is no `down → up` edge, so the `up` script never fires and the
router stays on the backup **permanently**.

Symptom: default route stuck at `Xs` while `/ping 8.8.8.8` succeeds and the probe route
shows `As`.

### 2. Validate the probe target

A target that answers manual pings perfectly can still fail every netwatch test. See
Step 6.

### 3. Netwatch defaults flap

Three false failovers in seven minutes. Each flap flushes the connection table and
bounces traffic between uplinks — worse than the outages it protects against. See
Step 9.

### 4. Inline netwatch scripts corrupt the entry

Always use named scripts. See Step 9.

### RouterOS 7.23 syntax notes

| Wrong | Right |
| --- | --- |
| `type=blackhole` | `blackhole` (valueless flag, place last) |
| `blackhole=yes` | `blackhole` |
| `thr-max-rtt=1s` | `thr-max=1s` |
| `configuration.country=Iran` | tab-complete — long ISO-style names |

---

## Checklist

- [ ] Step 0 — board, RouterOS version, **radio band mapping** recorded
- [ ] All three subnets confirmed distinct
- [ ] `<IRANCELL-GW>` verified (not assumed)
- [ ] Reset performed, laptop on ether2–5
- [ ] LAN up, SSH to `192.168.20.1` working
- [ ] Firewall and NAT in place **before** any WAN connected
- [ ] WAN1 bound, `/ping 8.8.8.8` works
- [ ] Irancell SSID read from scan, signal better than -70 dBm
- [ ] WAN2 bound, traceroute hop 0 = `<IRANCELL-GW>`
- [ ] All six routes present, both blackholes flagged
- [ ] Scripts use **escaped-dot** regex matching the real subnets
- [ ] Scripts tested manually before netwatch
- [ ] Both netwatch entries `up` and stable
- [ ] Test A passes (simulated loss)
- [ ] Test B passes (modem power-cycle, waited 3–5 min)
- [ ] NTP synchronised
- [ ] `/export` downloaded off the device
