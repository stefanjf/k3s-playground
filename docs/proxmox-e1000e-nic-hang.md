# Proxmox: e1000e network card hang (Intel I217-V)

**Status:** workaround applied 2026-12-30 and confirmed to load at boot. Not yet proven to stop the hangs. Replacing the card is recommended; see [No network after a restart](#no-network-after-a-restart).

## Symptoms

- The Proxmox host and all its VMs drop off the network and stay off until the host is rebooted.
- The host itself keeps running, and the link still shows as up at 1 Gb/s.
- The kernel log repeats this about every two seconds:

  ```
  e1000e 0000:00:19.0 eno1: Detected Hardware Unit Hang
  ```

## Affected system

| Item | Value |
|---|---|
| Motherboard | Gigabyte Z87MX-D3H, BIOS F3 (2013-05-16) |
| Network card | Onboard Intel I217-V, PCI ID `8086:153b` |
| Driver | `e1000e` |
| Proxmox VE | 8.4.18 during the hangs, 8.4.21 since 2026-12-30 |
| Kernel | 6.8.12-20-pve during the hangs, 6.8.12-43-pve since 2026-12-30 |
| Interface | `eno1`, a member of bridge `vmbr0` |

## History

| Hang started | Host rebooted | Approx. outage | Log entries |
|---|---|---|---|
| 2026-07-29 12:24 | 2026-08-01 10:04 | 3 days | 125,399 |
| 2026-08-09 02:06 | 2026-08-16 19:23 | 8 days | 333,511 |
| 2026-12-28 12:57 | 2026-12-30 13:17 | 2 days | 87,000 |

Each row is a single lockup, logged repeatedly. The hangs began 2 to 37 days after a boot. The logs showed no clear trigger.

## Likely cause

The card's transmit unit locks up and does not recover. This is a widely reported problem with Intel cards that use the `e1000e` driver, and it is commonly linked to TCP segmentation offload (TSO), where the card splits large chunks of data into packets itself.

The link to offloading on this host is inferred from those reports. It has not been proven here.

## Workaround applied

Turn off these offloads so that the CPU does the work instead:

- **TSO:** the card splits outgoing data into packets
- **GSO:** Linux delays splitting outgoing data until just before the card
- **GRO:** Linux merges incoming packets

Applied to the running system:

```bash
ethtool -K eno1 tso off gso off gro off
```

Applied at every boot, by adding the `post-up` line to the existing `eno1` section of `/etc/network/interfaces`:

```
iface eno1 inet static
	...
	post-up /usr/sbin/ethtool -K eno1 tso off gso off gro off
```

The original file is saved on the host as `/root/interfaces.bak-2026-12-30`.

The expected cost is slightly higher CPU use during large transfers.

## Is it working?

Check that the offloads are off. The boot-time setting was confirmed after a restart on 2026-12-30:

```bash
ethtool -k eno1 | grep -E '^(tcp-seg|generic-seg|generic-rec)'
```

All three lines should say `off`.

Count hangs since the last boot:

```bash
journalctl -k -b | grep -c 'Detected Hardware Unit Hang'
```

This should print `0`. Because a hang has taken up to 37 days to appear, allow at least two months before treating this as fixed.

## No network after a restart

On 2026-12-30 at 17:07, the host was restarted remotely after the 8.4.21 update. It started normally, including the VMs, but nothing on it could be reached for at least 30 minutes.

- The card reported a normal 1 Gb/s link, and the bridge was forwarding.
- `Detected Hardware Unit Hang` was **not** logged, so this was not the usual hang.
- The offloads were set to off in the boot configuration, so the workaround does not prevent this.
- The network worked again on the next start, at 17:52. The log shows no clean shutdown before it, so the power was probably cut.

The cause is not proven. The same network chip is the main suspect, but a switch or router fault has not been ruled out.

Until the card is replaced:

- Avoid restarting the host remotely unless someone is nearby.
- If it cannot be reached after a restart, shut it down with a short press of the power button, unplug it for a minute, then start it again.

## If it hangs again

1. From the local console, try resetting the card: `ip link set eno1 down && ip link set eno1 up`. This has not been tested on this host. If it does not help, reboot.
2. Consider an automatic check that resets the card, then reboots the host if the reset fails. **This is not installed.**
3. Replace the card with a PCIe one that does not use the `e1000e` driver, such as an Intel i210. This is the most dependable fix.

## Undo

1. Remove the `post-up` line from `/etc/network/interfaces`.
2. Run `ethtool -K eno1 tso on gso on gro on`.

## Related

`eno1` has its own IP address and gateway even though it belongs to `vmbr0`. This causes a routing error at boot. It is probably not related to the hangs and has not been changed.

## References

- [Proxmox forum: e1000e eno1: Detected Hardware Unit Hang](https://forum.proxmox.com/threads/e1000e-eno1-detected-hardware-unit-hang.59928/latest)
- [Proxmox forum: Intel NIC e1000e hardware unit hang](https://forum.proxmox.com/posts/767571/)
- [Proxmox forum: e1000 driver hang](https://forum.proxmox.com/threads/e1000-driver-hang.58284/post-856987)
