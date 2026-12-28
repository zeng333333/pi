# 树莓派 Zero W 联网与 SSH 的四种方案

> 记录时间：2026-12-27
> 对象：32GB microSD + Raspberry Pi OS 2023-05-03（Debian Bullseye, 32 位 armhf, Lite）+ Pi Zero W
> 目的：在这块卡已经跑过首次启动、又不想每次拆卡的前提下，稳定拿到 shell。

---

## 0. 结论先行

| 方案 | 一句话 | 需要什么 | 改哪里 | 长期价值 |
|---|---|---|---|---|
| **A** USB-TTL 串口 | 从 GPIO14/15 进控制台 | USB-TTL 模块 + 3 根杜邦线 | 不用改 | 中：能看内核日志，救砖 |
| **B** 拆卡改 ext4 | 挂根分区直接改配置文件 | macOS 装 ext4fuse / Windows 装 WSL2 | 根分区 `/etc` | 低：每次都要拆卡 |
| **C** 重刷 + Imager | 烧卡时把 WiFi/SSH 写进去 | 读卡器（会清空数据） | 无 | 中：一次性搞定，但清数据 |
| **D** USB Gadget 通道 | 把 Zero W 变成 USB 网卡/串口 | 一根数据线 | boot 分区 + 首次进系统一次 | **最高：插线就能进，永久有效** |

**推荐组合：D 打底 + A 当保险**。D 解决"永远能进去"，A 解决"系统起不来时也能看"。

---

## 1. 背景：为什么原来那套"放文件上电自动连"失效了

老流程是：boot 分区放 `wpa_supplicant.conf`（可再放一个空的 `ssh` 文件）→ 上电 → `firstboot` 把它搬进系统并联网。

**失效原因有两条，都很具体：**

1. `firstboot` 只跑一次。这张卡上有 `._userconf.txt` 残留（说明 `userconf.txt` 已被消费），根分区也已扩容到整卡 —— 都是"已经启动过"的痕迹。之后再往 boot 分区丢文件，系统不再读取。
2. 从 **Bookworm（2023-10）** 起，Raspberry Pi OS 改用 NetworkManager，`wpa_supplicant.conf` 这套机制被彻底移除；Imager 现在写的是 `/etc/NetworkManager/system-connections/*.nmconnection`。所以网上大部分教程在 Bookworm / Trixie 上根本不起作用。

本书这张卡是 **Bullseye**，`wpa_supplicant` 仍然有效，但**必须改根分区里那一份**，不是 boot 分区。

---

## 2. 方案 A：USB-TTL 串口控制台

### 前提：卡上已开串口控制台

本卡的 `cmdline.txt` 里有 `console=serial0,115200`，说明串口控制台默认开在 GPIO14/15。这是方案 A 能用的根本原因。

### 接线（只接三根，千万别接电源）

| USB-TTL | Zero W | 物理脚 |
|---|---|---|
| RX | GPIO14 (TXD) | 8 |
| TX | GPIO15 (RXD) | 10 |
| GND | GND | 6 |

Pi 自己供电，**不要接 5V / 3.3V**。

### macOS 连接

```bash
ls /dev/tty.usbserial* /dev/tty.usbmodem*     # 找设备名（CH340 / CP2102）
screen /dev/tty.usbserial-1410 115200          # 退出：Ctrl-A 然后 K
```

### 登录后改网络（Bullseye）

```bash
sudo raspi-config                     # 5 Localisation Options → L5 WLAN Country → CN

sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
sudo chmod 600 /etc/wpa_supplicant/wpa_supplicant.conf
sudo wpa_cli -i wlan0 reconfigure
sudo systemctl restart dhcpcd         # Bullseye 用 dhcpcd 拿 IP

iwconfig wlan0                        # 是否关联
ip -4 addr show wlan0                 # 拿到的 IP
```

配置模板（多网络靠 `priority` 排序，SSID 有中文/空格必须加引号）：

```ini
country=CN
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="家里WiFi"
    psk="密码"
    priority=10
}

network={
    ssid="手机热点"
    psk="热点密码"
    priority=1
}
```

### 注意事项

- Zero W **只有 2.4GHz**，路由只开 5G 就永远连不上。
- 路由器安全模式别用 **WPA3-only（SAE）**，老 `wpa_supplicant` 协商不上。
- `country=CN` 必须对，否则 12/13 信道不可用。
- 想把这根 UART 让给设备通信时，要关掉控制台：`cmdline.txt` 删掉 `console=serial0,115200`，或 `raspi-config` 里关 login shell、保留 hardware enabled。

---

## 3. 方案 B：拆卡改 ext4 根分区

配置文件位置（都在 `disk2s2` 里）：

| 内容 | 路径 |
|---|---|
| WiFi 凭据 | `/etc/wpa_supplicant/wpa_supplicant.conf` |
| 静态 IP（Bullseye） | `/etc/dhcpcd.conf` 末尾 |
| 主机名 | `/etc/hostname` + `/etc/hosts` |
| SSH 状态 | `/etc/systemd/system/ssh.service` 的 enable 状态 |

静态 IP 追加示例：

```
interface wlan0
static ip_address=192.168.1.50/24
static routers=192.168.1.1
static domain_name_servers=192.168.1.1 8.8.8.8
```

### macOS 侧

```bash
brew install ext4fuse macfuse
sudo ext4fuse /dev/disk2s2 /tmp/rootfs -o allow_other   # 只读；需放开内核扩展授权
```

macFUSE 还要在"系统设置 → 隐私与安全性"里允许扩展，之后可能要重启 —— **摩擦很大，不划算**。

### Windows 侧

Windows **原生完全不认 ext4**（Win11 也一样）。三条替代路：

1. **WSL2 挂载**（唯一能真正"改"的干净办法）。需管理员 + 先 `wsl --update`（老内核 5.10.16 不带 `--mount`）：

   ```powershell
   # 卡若被挂成盘符，先卸掉，否则 WSL 认为设备被占用
   Remove-PartitionAccessPath -DiskNumber 3 -PartitionNumber 1 -AccessPath "G:\"
   wsl --mount \\.\PHYSICALDRIVE3 --partition 2 --type ext4
   # WSL 内出现在 /mnt/wsl/PHYSICALDRIVE3p2
   ```

   改文件时用 `sudo` 编辑，保持 root 属主，否则服务读不到配置。
2. **DiskInternals Linux Reader**：只读，能浏览能导出，**改不了**。
3. **Paragon ExtFS / Ext2Fsd**：可写，但写系统分区翻车概率不低，不推荐。

**结论：Windows 上"能行但麻烦"，且完全没必要** —— 见方案 D，全部改动都在 FAT32 上。

---

## 4. 方案 C：重刷 + Raspberry Pi Imager 预配置

适合"接受清空数据、想要一次到位"的场景。

1. Imager 选 **Raspberry Pi OS Lite (32-bit)**（Zero W 只有 512MB，别选桌面版）。
2. `Ctrl+Shift+X` 打开高级设置：主机名、用户名密码、WiFi（国家 CN + SSID + 密码）、启用 SSH（建议填公钥）、时区。
3. 写卡 → 插卡上电 → 30~60 秒后可 `ssh <用户名>@raspberrypi.local`。

**注意**：Bookworm 起 Imager 写的是 NetworkManager 的 `.nmconnection`，不是 `wpa_supplicant.conf`；照老教程手放文件会失效。

---

## 5. 方案 D：USB Gadget 常驻通道（本项目采用）

### 5.1 原理

Zero W 上标着 **USB**（不是 PWR IN）的 micro USB 是 **OTG 口**，可以被配置成"设备"而不是"主机"，也就是把 Pi 伪装成电脑的外设：

| 形态 | 主机上看到 | 驱动 | 适合 |
|---|---|---|---|
| `g_ether` | 网卡（Windows: RNDIS / macOS: `RNDIS/Ethernet Gadget`） | Windows 10+ 自带 RNDIS；macOS 走 CDC-ECM 免驱 | SSH / SCP / HTTP，跑什么都行 |
| `g_serial` | 虚拟串口（`COMx` / `/dev/tty.usbmodem*`） | Win10+ 自带 `usbser.sys`；macOS 免驱 | 纯文本登录、看启动日志 |

两者**不能同时生效** —— 它们抢同一个 USB 设备控制器（UDC），先加载的赢。默认选 `g_ether`。

### 5.2 三个文件（全部在 boot 分区，Windows/macOS 原生可改）

**① `config.txt` 末尾**

```ini
dtoverlay=dwc2
```

**② `cmdline.txt`（保持单行，`root=PARTUUID=...` 不许动）末尾追加**

```
modules-load=dwc2,g_ether
```

**③ `firstrun.sh`（新建在 boot 根目录，**必须 LF 行尾、无 BOM**）**

```bash
#!/bin/bash
set +e

# 开 SSH 并确保主机密钥存在
systemctl enable ssh
ssh-keygen -A
rm -rf /boot/ssh

# usb0 固定地址
if ! grep -q '^interface usb0' /etc/dhcpcd.conf; then
  printf '\ninterface usb0\nstatic ip_address=192.168.7.2/24\n' >> /etc/dhcpcd.conf
fi

# 自毁并摘掉内核参数，防止每次开机重复执行
rm -f /boot/firstrun.sh
sed -i 's| systemd.run.*||g' /boot/cmdline.txt

exit 0
```

**④ `cmdline.txt` 再追加执行入口（和 ② 在同一行）**

```
systemd.run=/boot/firstrun.sh systemd.run_success_action=reboot systemd.unit=kernel-command-line.target
```

> 机制说明：`systemd.run=` 是**内核命令行**参数，判断条件是"文件在不在"，**不依赖"是不是第一次启动"**。所以对已经跑过的卡照样有效，且可反复使用。Imager 的"高级设置"用的就是这个机制。

### 5.3 主机侧网络

Pi 侧固定 `192.168.7.2`，主机侧给那块虚拟网卡配同网段地址：

**Windows**（`ncpa.cpl` → "USB 以太网 / RNDIS" → IPv4 手动）

```
IP       192.168.7.1
掩码     255.255.255.0
网关     留空
```

**macOS**（系统设置 → 网络 → RNDIS/Ethernet Gadget → IPv4 手动）或命令行：

```bash
sudo networksetup -setmanual "RNDIS/Ethernet Gadget" 192.168.7.1 255.255.255.0
```

### 5.4 验证与 SSH

```bash
ifconfig | grep -A3 "^en"        # 找到那块新接口（常见 en6/en7），看 inet 是否 192.168.7.1
ping -c 3 192.168.7.2           # 通则说明链路 OK
ssh <用户名>@192.168.7.2         # 用户名是当年 userconf.txt 里设的那个，不是默认 pi
```

不知道用户名时：

```bash
dns-sd -B _ssh._tcp local        # 列出 Pi 广播的 SSH 服务，能看到主机名
ssh <主机名>.local
```

Windows 侧用 `ping 192.168.7.2` + `ssh`（自带 OpenSSH Client），或 PuTTY / MobaXterm。

---

## 6. 本次实际落地记录

在这张卡上已完成的改动（**行尾统一 LF、无 BOM，已核对 `CR=0`**）：

| 文件 | 改动 |
|---|---|
| `config.txt` | 末尾加 `dtoverlay=dwc2`；备份 `config.txt.bak` |
| `cmdline.txt` | 单行追加 `modules-load=dwc2,g_ether systemd.run=/boot/firstrun.sh systemd.run_success_action=reboot systemd.unit=kernel-command-line.target`；备份 `cmdline.txt.bak` |
| `firstrun.sh` | 新建，内容见 5.2 ③ |

第一次上电行为：改配置 → **自动重启一次** → 第二次启动起 `usb0` 生效、SSH 常开。

> 这次 `firstrun.sh` **没有配 WiFi**（未提供 SSID/密码），开机后 Pi 只有 USB 这一条网络通路。

---

## 7. 日常维护命令

### 通过 USB 通道加 / 换 WiFi

```bash
sudo wpa_passphrase "SSID" "密码" | sudo tee /etc/wpa_supplicant/wpa_supplicant.conf >/dev/null
sudo chmod 600 /etc/wpa_supplicant/wpa_supplicant.conf
sudo wpa_cli -i wlan0 reconfigure
# 或逐个管理
sudo wpa_cli -i wlan0 list_networks
sudo wpa_cli -i wlan0 add_network
sudo wpa_cli -i wlan0 set_network 1 ssid '"SSID"'
sudo wpa_cli -i wlan0 set_network 1 psk '"密码"'
sudo wpa_cli -i wlan0 enable_network 1
sudo wpa_cli -i wlan0 save_config
```

### 再触发一次"上电自动配置"

往 boot 分区重新放 `firstrun.sh`，并在 `cmdline.txt` 末尾加回 `systemd.run=/boot/firstrun.sh systemd.run_success_action=reboot systemd.unit=kernel-command-line.target` 即可 —— 可以无限次重复使用。

### 整卡备份 / 还原

```bash
# macOS
sudo dd if=/dev/rdisk2 of=~/Desktop/pi-zero-w-$(date +%Y%m%d).img bs=4m

# 写回另一张卡（务必确认盘符）
sudo dd if=pi-zero-w-20261227.img of=/dev/rdisk2 bs=4m conv=sync
```

改完 boot 分区文件后一定先安全弹出再拔卡。

---

## 8. 排错清单

| 现象 | 最可能的原因 |
|---|---|
| 主机上没有出现新网卡 | 线是**充电线**（不传数据）；插在了 PWR IN 口；`dtoverlay=dwc2` 没生效 |
| 网卡出现但 ping 不通 | 主机侧没设 `192.168.7.1`，或设成了别的网段；Pi 的 `dhcpcd.conf` 没写进 usb0 |
| ping 通但 SSH 拒绝 | `ssh` 是**目录不是文件**（本卡历史遗留），脚本已 `rm -rf` 并 `systemctl enable ssh`；确认用户名正确 |
| 上电后完全没动静 | `firstrun.sh` 是 CRLF 行尾，`bash^M` 直接失败 → 用 VSCode 切 LF 或 PowerShell 写 |
| 反复重启死循环 | 脚本结尾没有自毁那两行（`rm -f /boot/firstrun.sh` + `sed`） |
| WiFi 连不上 | Zero W 只有 2.4G；WPA3-only 不支持；国家码没设 CN |
| 内核根本没加载 gadget | `cmdline.txt` 必须是**单行**，换行会把 `modules-load` 变成无效参数 |
