# Mac 检查 DNS 设置并重置

连接公司网络时，需要先连接公司的 VPN，连接时会更改 mac 的 dns 地址，比如改成了 192.0.2.54。关闭 vpn 时，理论上来说应该恢复 dns。但是有时候可能没能成功恢复，导致 vpn 退出了，dns 却还是原来的，从而上不了网了。此时我们需要手动恢复。

本文中的 DNS 服务器 IP 地址已脱敏，仅为文档示例，不能直接用于实际 DNS 配置。

使用以下命令检查 dns 设置：

```bash
$ scutil --dns
DNS configuration

resolver #1
  nameserver[0] : 192.0.2.53
  nameserver[1] : 192.0.2.54
  flags    : Request A records
  reach    : 0x00000002 (Reachable)

resolver #2
  domain   : local
  options  : mdns
  timeout  : 5
  flags    : Request A records
  reach    : 0x00000000 (Not Reachable)
  order    : 300000

resolver #3
  domain   : 254.169.in-addr.arpa
  options  : mdns
  timeout  : 5
  flags    : Request A records
  reach    : 0x00000000 (Not Reachable)
  order    : 300200

resolver #4
  domain   : 8.e.f.ip6.arpa
  options  : mdns
  timeout  : 5
  flags    : Request A records
  reach    : 0x00000000 (Not Reachable)
  order    : 300400

resolver #5
  domain   : 9.e.f.ip6.arpa
  options  : mdns
  timeout  : 5
  flags    : Request A records
  reach    : 0x00000000 (Not Reachable)
  order    : 300600

resolver #6
  domain   : a.e.f.ip6.arpa
  options  : mdns
  timeout  : 5
  flags    : Request A records
  reach    : 0x00000000 (Not Reachable)
  order    : 300800

resolver #7
  domain   : b.e.f.ip6.arpa
  options  : mdns
  timeout  : 5
  flags    : Request A records
  reach    : 0x00000000 (Not Reachable)
  order    : 301000

DNS configuration (for scoped queries)

resolver #1
  nameserver[0] : 192.0.2.53
  nameserver[1] : 192.0.2.54
  if_index : 11 (en0)
  flags    : Scoped, Request A records
  reach    : 0x00000000 (Not Reachable)
```

## 重置 DNS 设置

将 Wi-Fi 的手动 DNS 服务器设为空，让网络自动提供 DNS：

```bash
$ networksetup -setdnsservers Wi-Fi Empty
```

命令成功时通常没有输出。再检查 DNS 设置：

```bash
$ scutil --dns
DNS configuration

resolver #1
  nameserver[0] : 192.0.2.1
  if_index : 11 (en0)
  flags    : Request A records
  reach    : 0x00020002 (Reachable,Directly Reachable Address)
  ...
```

输出为截取示例，地址已脱敏；实际 DNS 取决于当前网络。

*这篇 TIL 在 Skydive 的协助下完成。*
