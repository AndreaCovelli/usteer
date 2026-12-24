# usteer

usteer is a client steering daemon written for OpenWrt.

Its goal is to optimize roaming behavior of wireless clients (STAs) in a ESS consisting of multiple BSS / APs.

## Functions

 - Synchronization of Neighbor Reports between multiple APs
 - Policy-based decisions for probe- / association- / authentication requests received from STAs
 - Requesting clients to roam to a different BSS based on SNR / signal-level
 - Channel-load based client steering to different BSS

## Installation

usteer is available from the OpenWrt packages feed and can be installed on devices running OpenWrt 21.02+ using opkg:

```
opkg update; opkg install usteer
```

## Tests

`tests/run.sh` builds the host tests for the list options of `set_config` and for the station policy exemption list, and runs them twice: as a plain build, then with AddressSanitizer, UndefinedBehaviorSanitizer and LeakSanitizer.

The tests need libubox built for the host and the libubus header. With an OpenWrt SDK in which the ubus package is compiled:

```
tests/run.sh "$SDK/staging_dir/host" "$SDK"/staging_dir/target-*/usr/include
```

## Changes in this fork

The branch `openwrt-devel-apk-version` is upstream `master` at `7532e12` (`ubus: added reassoc_delay and reason code`) plus:

 - A package version that apk accepts: the commit date as `YYYY.MM.DD`
 - The [station policy exemption list](#station-policy-exemption-list)
 - Fixes for the `ssid_list` and `aggressiveness_mac_list` copies that leaked on every `set_config` call, which the init script makes on each reload
 - A fix for a stack buffer overflow caused by `aggressiveness_mac_list` entries of 20 characters or more
 - Changes to `aggressiveness` and `aggressiveness_mac_list` also reach the stations usteer already knows
 - `band_steering_signal_threshold` (upstream pull request 28) and `reassociation_delay` are accepted by the ubus configuration, which ignored them
 - Two fixes from upstream pull request 18: the load comparison between the current and the target node was inverted, and band steering asked stations never seen on 5 GHz to move
 - BSS transition query and response fields are accepted as 8- or 32-bit integers, because hostapd on the OpenWrt main branch sends 32-bit values (upstream issue 27)
 - Upstream commits `4b27400` and `e654981`: a single unauthenticated UDP packet to the remote protocol port could crash usteerd
 - [Host tests](#tests) for the above

### Defaults

These defaults differ from upstream:

| Option | Fork | Upstream | Effect |
| --- | --- | --- | --- |
| `aggressiveness` | 2 | 3 | Requests announce disassociation without a timer, so a station that rejects a request stays connected. usteer kicks a station that does not answer after `roam_kick_delay`. |
| `band_steering_interval` | 120000 | 30000 | |
| `band_steering_signal_threshold` | 0 | 5 | The threshold is off, so stationary stations are band-steered. |

The comments in `openwrt/usteer/files/etc/config/usteer` describe all options.

### Station policy exemption list

`policy_exempt_sta_list` lists the MAC addresses of stations that usteer must leave alone, such as WDS or Multi-AP backhaul links that share the client SSID. Exempt stations are never steered, kicked, roamed, band-steered or sent link measurement requests, and hostapd instead of usteer answers their BSS transition queries. They stay visible in `ubus call usteer connected_clients` with `policy_exempt: true`.

```
uci add_list usteer.@usteer[0].policy_exempt_sta_list='02:00:00:00:00:01'
uci commit usteer
/etc/init.d/usteer reload
```

 - Each node only applies its own list, so set the same list on every AP.
 - Exempt stations still count towards the node load used by load kicks.
 - Invalid MAC addresses are ignored and logged.
 - The exemption takes precedence over `aggressiveness` and `aggressiveness_mac_list`.
 - `ubus call usteer update_config` without `policy_exempt_sta_list` clears the list until the next reload, as it does for `ssid_list`.

### Tests

`tests/run.sh` builds and runs the host tests twice, the second time with AddressSanitizer, UndefinedBehaviorSanitizer and LeakSanitizer. It needs a host build of libubox and the libubus header; the comment in the script and `.github/workflows/test.yml` show how to provide them.

## Submitting patches

usteer patches are welcome on the openwrt-devel mailing list.

Before submitting patches, check out OpenWrts guide on submission policies.

Make sure to add a `usteer` subject prefix using the `--subject-prefix` option when exporting the patch with `git format-patch`.
