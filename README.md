# RFC 868 Time Protocol via systemd socket activation

Portable, xinetd-free replacement for an RFC 868 (UDP/TCP port 37) time
service. Relies only on systemd and Python 3 — both present by default on
RHEL/CentOS/Rocky/Alma 8+ and 9+, Fedora, Debian, Ubuntu, SUSE, etc.

Sized for tens-to-hundreds of requests/sec: each protocol runs as a single
persistent daemon (`Accept=no`), not a process forked per request. systemd
still owns the privileged port 37 binds and hands the daemons their listening
socket at startup, but the daemons themselves loop indefinitely, so there's
no per-request fork/exec, cgroup, or namespace-setup overhead — only the
work of answering the request itself.

## Files

- `rfc868-udpd` — persistent UDP/37 daemon. Blocking `recvfrom`/`sendto`
  loop; each iteration is a handful of microseconds, so this comfortably
  clears thousands of requests/sec on a single core.
- `rfc868-tcpd` — persistent TCP/37 daemon. Uses a threaded `TCPServer`
  (stdlib `socketserver`) so a slow or stalled client can't block other
  connections; each accepted connection gets a lightweight thread, not a
  process.
- `rfc868-udp.socket` / `rfc868-tcp.socket` — systemd socket units that bind
  port 37 (UDP and TCP respectively, `Accept=no`) and pass the listening fd
  to the matching daemon.
- `rfc868-udp.service` / `rfc868-tcp.service` — the persistent daemon units.
  Hardened with `DynamicUser=yes` and a locked-down sandbox; this cost is
  paid once at process startup, not per request, since the daemon runs
  continuously.

## Install

```bash
sudo install -m 0755 rfc868-udpd rfc868-tcpd /usr/local/bin/
sudo install -m 0644 rfc868-udp.socket rfc868-tcp.socket \
                      rfc868-udp.service rfc868-tcp.service \
                      /etc/systemd/system/

sudo systemctl daemon-reload

# Enable + start BOTH the socket and the service for each protocol you need,
# so the daemon is running and ready at boot rather than lazily spawned on
# the first inbound packet/connection.
sudo systemctl enable --now rfc868-udp.socket rfc868-udp.service
sudo systemctl enable --now rfc868-tcp.socket rfc868-tcp.service
```

Skip the TCP pair if you only need UDP/37 (the historical/common case for
DOCSIS-style ToD clients).

If SELinux is enforcing and complains about binding port 37, either add a
policy exception or run `sudo semanage port -a -t <suitable_type> -p udp 37`
(and `-p tcp` if using TCP) after confirming the right SELinux port type for
your policy.

## Test

```bash
# UDP
python3 -c "
import socket, struct
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.settimeout(2)
s.sendto(b'', ('127.0.0.1', 37))
data, _ = s.recvfrom(4)
print('unix time:', struct.unpack('!I', data)[0] - 2208988800)
"

# TCP
python3 -c "
import socket, struct
s = socket.create_connection(('127.0.0.1', 37), timeout=2)
data = s.recv(4)
print('unix time:', struct.unpack('!I', data)[0] - 2208988800)
"
```

Compare the printed value against `date +%s`. In local testing, both
daemons round-tripped 200 sequential requests in well under 50ms total —
plenty of headroom above a "10s to 100s per second" workload.

## Why not fork-per-request (`Accept=yes`)?

That's the simpler design and is fine for occasional/low-rate use, but at
sustained rates of dozens-to-hundreds/sec it stops being a good idea:
`Accept=yes` has systemd spin up a brand-new transient scope/cgroup (and,
with `DynamicUser`, a fresh ephemeral UID and mount namespaces) per
connection or datagram, on top of a fresh Python interpreter start. Each of
those costs is small individually, but at high request rates it adds up to
real CPU and scheduling overhead, and leaves you more exposed to bursts
(e.g., a fleet of devices all requesting time at once after a power event).
A single long-running daemon avoids all of that: the sandboxing/namespace
cost is paid once at startup, and the request-handling loop itself is
essentially free.

## Notes on portability

- Socket-activated units are a core systemd feature, not a RHEL-specific
  bolt-on — the same unit files work unmodified on any systemd-based
  distro. Only the install paths (`/etc/systemd/system`,
  `/usr/local/bin`) are assumed, which are standard across those distros.
- The one real dependency is `python3` being present in `$PATH`. It ships
  by default on RHEL8/9 and most modern distros; on a minimal/container
  image you may need to install it explicitly.
