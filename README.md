# Examples

```shell
# Check if it can ping the gateway's IP
checkdog --check "ping -c 1 -W 3 172.16.16.1" --quiet /usr/bin/easytier-core -c /etc/easytier.toml
# Check if DNS works
checkdog --check "bash -c 'dig dns.alidns.com A +short +time=3 | grep -q 223.5.5.5'" --quiet /usr/bin/sing-box -D /var/lib/sing-box -C /etc/sing-box run
```
