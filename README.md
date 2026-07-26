# teams-sip-bridge

![License](https://img.shields.io/github/license/Param-Cloudtelecom/teams-sip-bridge) ![Top Language](https://img.shields.io/github/languages/top/Param-Cloudtelecom/teams-sip-bridge) ![Last Commit](https://img.shields.io/github/last-commit/Param-Cloudtelecom/teams-sip-bridge)


Bridges **Microsoft Teams Direct Routing** to an on-prem/Cloud PBX SIP
core — lets Teams users make and receive PSTN calls through an existing
FreeSWITCH/Kamailio deployment instead of (or alongside) Microsoft
Calling Plans.

## A note on accuracy, upfront

Microsoft's Direct Routing documentation specifies connecting through an
SBC from their **certified device list**. Kamailio is not on that list.
In practice, Direct Routing is a standards-based SIP/TLS/SRTP interface,
and it works against any compliant endpoint meeting the requirements
below — plenty of real deployments bridge this way. But Microsoft will
only provide official support troubleshooting against a certified SBC.
This repo documents how the protocol-level bridging actually works, not
a claim that this is Microsoft's supported path.

## Hard requirements Direct Routing actually enforces

1. **TLS only** — Teams will not negotiate SIP over plain UDP/TCP, full stop.
2. **SRTP mandatory** — no fallback to unencrypted media.
3. **A publicly-trusted TLS certificate** on the FQDN Teams routes to —
   self-signed or internal-CA certs are rejected at the TLS handshake,
   before SIP is even in play.
4. **OPTIONS heartbeat handling** — Teams pings the trunk periodically;
   miss enough of these and Teams marks the route unhealthy and stops
   sending it calls.
5. **Routing is by FQDN**, matching exactly what's configured in Teams
   Admin Center — not by IP.

⚠️ **Current as of this writing**: Microsoft is migrating Direct Routing's
trusted Certificate setup — as of around June 30, 2026, validation is
moving to a new CA, and certificates must carry the Server Authentication
EKU specifically to stay trusted. Anyone running a Direct Routing trunk
needs to confirm their certificate chain against Microsoft's current
requirements before that cutover, not just "is it from a public CA."

## Files

- [`kamailio/teams_direct_routing.cfg`](kamailio/teams_direct_routing.cfg) —
  routing logic: validates inbound traffic actually originates from
  Microsoft's documented Direct Routing IP ranges (`52.112.0.0/14` and
  `52.122.0.0/15`), answers the OPTIONS heartbeat, and hands off to the
  tenant's FreeSWITCH core using the same pattern as
  [`kamailio-sbc-router`](https://github.com/Param-Cloudtelecom/kamailio-sbc-router).
- [`kamailio/teams_dispatcher.list`](kamailio/teams_dispatcher.list) —
  Microsoft's three published Direct Routing FQDNs
  (`sip.pstnhub.microsoft.com`, `sip2.`, `sip3.`), in their documented
  priority order.

## Why validate the source IP at the SIP layer too

The network-layer firewall rule (only accept TLS from Microsoft's
documented ranges) is necessary but not sufficient on its own — Kamailio
checking the same ranges again at the routing-logic layer means a
misconfigured firewall rule doesn't silently become "anyone can claim to
be Teams and get routed to a tenant's PBX."

## Setup

```bash
cp kamailio/teams_dispatcher.list /etc/kamailio/teams_dispatcher.list
# Merge teams_direct_routing.cfg's routing logic into your main
# kamailio.cfg (see kamailio-sbc-router for the base config this layers onto)
kamailio -c -f /etc/kamailio/kamailio.cfg
```

Then, in Teams Admin Center: configure the Direct Routing SBC entry with
the FQDN your publicly-trusted certificate was issued for, matching what
this config expects to receive traffic on.
