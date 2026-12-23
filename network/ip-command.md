# 网络：ip 命令，现代 Linux 看地址就用它

```bash
# 看所有网卡的地址
ip addr

# 只看某块网卡
ip addr show eth0

# 看路由表：数据包往哪走
ip route

# 临时给网卡加个地址（重启失效）
sudo ip addr add 192.168.1.100/24 dev eth0

# 开关网卡
sudo ip link set eth0 up
sudo ip link set eth0 down
```

- `ip addr` 是 `ifconfig` 的继任者，新系统默认装它。
- `ip route` 看默认网关，网络不通时先看它在不在。
- 命令行改的地址重启就丢，要永久生效得写配置文件。
