# RHCSA Lab Report — Static IPv4, Hostname, Gateway, and DNS

**Farhan Muntasir · November 28, 2026 · RHEL 9 on Oracle VirtualBox**

The lab connection activated successfully. The final screenshot verifies all four requested settings on the running VM. The existing adapter still supplies the preferred IPv4 default route, and persistence after reboot remains to be verified.

## Practice question

Configure the Linux system with the following values and make the configuration persist after reboot.

| Setting | Required value | Purpose |
|---|---|---|
| Hostname | `station.domain40.example.com` | Identifies the machine. This fully qualified domain name (FQDN) contains the host label `station` and the domain `domain40.example.com`. Setting it locally does not publish a DNS record. |
| Static IPv4 address | `172.24.40.40/24` | Gives the interface a manually assigned address. The `/24` prefix corresponds to `255.255.255.0` and puts the host on `172.24.40.0/24`. |
| Default gateway | `172.24.40.1` | Supplies a next-hop router for destinations without a more specific route. The gateway is on the local subnet. |
| DNS server | `172.24.40.1` | Supplies a resolver for DNS queries. The exercise assigns routing and DNS to the same IP address. |

## Answer and implementation

The question’s example uses the legacy `ifcfg-eth0` file under `/etc/sysconfig/network-scripts/` and sets the hostname through `/etc/sysconfig/network`. This lab used NetworkManager and `hostnamectl` on RHEL 9. The same command-based approach applies to RHEL 10, which removed support for legacy `ifcfg` profiles.

First, identify active connection profiles with `nmcli connection show --active`. The VM showed `enp0s3` as both a profile and a device name. The target lab profile was `Ethernet connection 1`, attached to device `enp0s8`. A **device** is the network interface. A **connection profile** is the configuration NetworkManager can apply to that interface.

```bash
sudo hostnamectl set-hostname station.domain40.example.com

sudo nmcli connection modify "Ethernet connection 1" \
  ipv4.method manual \
  ipv4.addresses 172.24.40.40/24 \
  ipv4.gateway 172.24.40.1 \
  ipv4.dns 172.24.40.1 \
  connection.autoconnect yes

sudo nmcli connection up "Ethernet connection 1"
```

- `hostnamectl set-hostname` saves the static hostname in `/etc/hostname`.
- `ipv4.method manual` selects static IPv4 configuration. The next three properties supply the address and prefix, gateway, and DNS server.
- `connection.autoconnect yes` allows NetworkManager to activate the saved profile automatically when the device is available.
- `connection modify` saves the profile. `connection up` applies it to the running interface. VirtualBox’s console is useful here because replacing an active IP can interrupt SSH.

## Troubleshooting

| What appeared | Cause and correction |
|---|---|
| `unknown connection 'Wired connection 1'` | That name was an example. The actual profile name from the `NAME` column was `Ethernet connection 1`. Quotes preserve its spaces. |
| `invalid property 'method.manual'` | The property and its value require a space. The correct syntax is `ipv4.method manual`. |
| Two IPv4 default routes | The DHCP route via `10.0.2.2` on `enp0s3` had metric **100**. The static route via `172.24.40.1` on `enp0s8` had metric **101**. For these default routes, the lower metric gives the DHCP route priority. If the exercise requires the lab route to be preferred and the lab gateway can route that traffic, set `ipv4.route-metric 90` on the lab profile, reactivate it, and check the route again. This adjustment was optional and was not observed in the lab evidence. |

## Verification and result

| Command | Observed output |
|---|---|
| `sudo nmcli connection up "Ethernet connection 1"` | `Connection successfully activated` |
| `hostnamectl --static` | `station.domain40.example.com` |
| `ip -4 -br addr show dev enp0s8` | `enp0s8 UP 172.24.40.40/24` |
| `ip -4 route show default` | `default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100` and `default via 172.24.40.1 dev enp0s8 proto static metric 101` |
| `nmcli -f IP4.DNS device show enp0s8` | `IP4.DNS[1]: 172.24.40.1` |

To finish the persistence check, reboot the VM and repeat the hostname, address, route, and DNS checks. The DNS listing confirms the resolver is configured. A lookup for a known lab record using that resolver would verify DNS service, and a route lookup such as `ip -4 route get 1.1.1.1` would show the selected path without sending traffic.

## Appendix — RHEL 9 login recovery

Before the network exercise, the VM showed the graphical login for Farhan. If another account such as `admin1` has working sudo access, it can run `sudo passwd farhan` after confirming the account’s actual username. Alternatively, the lab reached the local GRUB recovery shell. The later terminal screenshot shows a successful session as `farhan`. It does not show the password change command itself.

To reproduce the documented recovery procedure on the lab VM, restart, highlight the normal RHEL entry in GRUB, and press **e**. Append a space and `rd.break` to the end of the line beginning with `linux`, then press **Ctrl+X**. At `switch_root:/#`, click **Capture** if VirtualBox asks for keyboard capture. **Right Ctrl** releases it. The CPU warning on the boot screen referred to a future major release, and startup continued to the recovery prompt.

```bash
mount -o remount,rw /sysroot
chroot /sysroot
getent passwd | cut -d: -f1,5,6
passwd farhan
touch /.autorelabel
exit
exit
```

Confirm the username in the first field before running `passwd`. Enter the new password twice and wait for success before proceeding. The remount makes the installed filesystem writable, `chroot` targets the installed system, and `passwd farhan` changes the named account. The `/.autorelabel` marker schedules SELinux relabeling. The two `exit` commands leave the installed-system shell and then the recovery shell. Let startup and relabeling finish before testing the new login.

## References

- [Red Hat Enterprise Linux 10 networking guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html-single/configuring_and_managing_networking/index)
- [Red Hat Enterprise Linux 9 basic system settings](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html-single/configuring_basic_system_settings/index)
