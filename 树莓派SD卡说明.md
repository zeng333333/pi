# 树莓派 SD 卡说明（bootfs 实测档案）

> 记录时间：2026-12-27 ｜ 挂载点：`/Volumes/bootfs` ｜ 设备节点：`/dev/disk2`
> 结论先行：这是一张 **32GB microSD，装了 2023-05-03 版 Raspberry Pi OS（32 位 armhf / Lite 系）**，已经至少启动过一次（首次配置已完成），当前 boot 分区里的配置几乎全是出厂默认值。

---

## 1. 物理介质与分区表

| 项目 | 实测值 |
|---|---|
| 设备节点 | `/dev/disk2`（external, physical, USB 读卡器） |
| 总容量 | 31.9 GB（31,914,983,424 字节） |
| 分区表 | MBR（`FDisk_partition_scheme`） |
| 分区 1 | FAT32，卷标 `bootfs`，268.4 MB，挂载于 `/Volumes/bootfs` |
| 分区 2 | Linux（ext4 根分区），31.6 GB，**macOS 不挂载** |

两张分区的分工是老式树莓派布局：**小 FAT32 分区放固件和内核，大 ext4 分区放整个根文件系统**。所以你能在访达里看到的只是一张卡的"引导头"，系统本体（`/etc`、`/home`、已装软件）全在看不见的 `disk2s2` 里。

根分区已经占满整张卡，说明 **`firstboot` 的自动扩容已执行过** —— 这是判断"卡被启动过"的第二条证据。

---

## 2. 镜像身份

`issue.txt` 是最可靠的"出生证明"：

```
Raspberry Pi reference 2023-05-03
Generated using pi-gen, https://github.com/RPi-Distro/pi-gen, 47eee1f0..., stage2
```

- **版本**：Raspberry Pi OS 2023-05-03 版（对应 Debian **Bullseye**），pi-gen 的 `stage2` 构建结果，即 **Lite 档**（无桌面环境）。
- **架构**：**32 位 armhf**。依据是 `kernel.img`（ARMv6 内核）存在 —— arm64 镜像里只有 `kernel8.img`，不会有 `kernel.img`。
- **写入时间**：`ssh` 目录与 `._userconf.txt` 的时间戳为 `2023-07-12`；其余固件/内核文件是镜像构建日 `2023-04-05`，`config.txt` 为 `2023-05-03`，`cmdline.txt` 为 `1980-01-01`（未被动过）。
- **适配机型**：dtb 覆盖 Pi 1 到 Pi 4 / CM4 / Zero 2 W，其中 `bcm2708-rpi-zero-w.dtb` 明确写着 `raspberrypi,model-zero-w`，**Zero W 完全支持**。

---

## 3. bootfs 里的文件，各管什么

### 3.1 启动链固件（GPU 先跑，再叫醒 CPU）

| 文件 | 作用 |
|---|---|
| `bootcode.bin` | 一上电由 GPU 执行的第一段代码，负责读 SD 卡、找 `start.elf` |
| `start.elf` / `start_x.elf` / `start_cd.elf` / `start_db.elf` | GPU 固件主体（`_x` 带摄像头支持，`_cd` 精简版，`_db` 调试版），**Zero/Zero W 用这一组** |
| `start4.elf` / `start4x.elf` / `start4cd.elf` / `start4db.elf` | Pi 4 专用固件，Zero W 用不到 |
| `fixup.dat` / `fixup4*.dat` | 与 `start*.elf` 配对的内存分割配置，必须同版本并存 |

### 3.2 内核（按 CPU 架构分文件）

| 文件 | 大小 | 对应机型 |
|---|---|---|
| `kernel.img` | 6.5 MB | **ARMv6**：Pi 1、Zero、**Zero W** ← 你的板子走这条 |
| `kernel7.img` | 6.8 MB | ARMv7 32 位：Pi 2、Pi 3 |
| `kernel7l.img` | 7.2 MB | ARMv7 + LPAE：Pi 4（32 位） |
| `kernel8.img` | 8.2 MB | ARMv8 64 位：Pi 3/4 的 64 位启动 |

四个内核同时躺着是正常现象 —— 固件会按板子型号自动挑，不是"多装了系统"。

### 3.3 设备树与 overlay

- `bcm27xx-*.dtb`（共 19 个）：每块板一份硬件描述，固件按板 ID 自动选。**不要手动指定**，否则换板会挂。
- `overlays/`：**283 个** `.dtbo`，用来动态打开 GPIO 外设功能（`disable-bt`、`miniuart-bt`、`w1-gpio`、`dwc2`、`i2c-rtc` 等）。用法：`config.txt` 里写 `dtoverlay=<名字>`。完整参数表在 `overlays/README`（本分区未附带，官方文档在线可查）。

### 3.4 两个配置文件

`config.txt`（GPU 固件读，管硬件开关）：

```
dtparam=audio=on                # 加载 snd_bcm2835 声卡
camera_auto_detect=1            # 自动探测 CSI 摄像头并加载对应 overlay
display_auto_detect=1           # 自动探测 DSI 屏
dtoverlay=vc4-kms-v3d           # 启用 KMS 图形驱动（要显存，Zero 上偏重）
max_framebuffers=2
disable_overscan=1
[cm4]  otg_mode=1               # CM4 走 XHCI 主机模式
[pi4]  arm_boost=1
```

`cmdline.txt`（内核读，管启动参数，**必须单行**）：

```
console=serial0,115200 console=tty1 root=PARTUUID=aab5d4fa-02 rootfstype=ext4 fsck.repair=yes rootwait
```

逐项含义：
- `console=serial0,115200` —— **串口控制台开着，115200 8N1**。好处是能接 USB-TTL 看启动日志；代价是 **GPIO14/15（ttyAMA0）被内核占为登录终端**，你想用它跟设备通信必须先关掉这个控制台。
- `root=PARTUUID=aab5d4fa-02` —— 根分区按分区 UUID 定位（不是 `/dev/mmcblk0p2`），这一串是**这张卡独有**的，换卡/克隆时要注意。
- `fsck.repair=yes` + `rootwait` —— 开机自动修文件系统、等 SD 卡就绪。

### 3.5 首次启动标志文件

| 东西 | 说明 |
|---|---|
| `ssh/`（空目录） | 开 SSH 的标准做法是在本分区放一个**无扩展名的空文件** `ssh`；这里是**目录形态**，不一定被 firstboot 认到，建议删掉重建为文件 |
| `._userconf.txt` | 苹果系统生成的附属文件，说明这里**曾有过** `userconf.txt`（预置用户名+加密密码）—— 它已被 firstboot 消费掉，**证明卡已经启动过至少一次** |
| 无 `wpa_supplicant.conf` | WiFi 预置文件不在本分区：要么从未配过，要么已被 firstboot 搬进根分区的 `/etc/wpa_supplicant/`。**仅凭 bootfs 无法判断有没有连过网** |

> `System Volume Information`、`.Spotlight-V100`、`.fseventsd` 是 Windows/macOS 访问 FAT32 留下的垃圾目录，可以忽略，不影响启动。

---

## 4. 这张卡的现状判断

1. **可用**：固件、四个内核、19 个 dtb、283 个 overlay 齐全，没有缺文件，能正常引导 Zero W。
2. **32 位 Lite**：对 512MB 内存的 Zero W 是正确的选择，别往这上面装 Desktop。
3. **配置未改**：`config.txt` / `cmdline.txt` 时间戳还是镜像构建日，说明没人动过 I2C/SPI/UART/摄像头开关。
4. **已跑过首次配置**：`userconf.txt` 被消费、根分区已扩容到整卡。
5. **SSH 状态存疑**：`ssh` 是目录不是文件，若开不了机连不上，先把它改成文件重试。

---

## 5. 给 Zero W 用的建议改法

在 `config.txt` 末尾加（Zero W 场景）：

```ini
# 省内存：Zero W 不做图形界面就关掉 KMS 驱动
# dtoverlay=vc4-kms-v3d   ← 默认已开，如无 HDMI 需求可注释掉此行

# USB 从设备模式（把 OTG 口当串口/网卡用），需配合 config.txt + 内核模块
dtoverlay=dwc2

# 蓝牙让出 UART（若要用 GPIO14/15 做高速串口）
dtoverlay=disable-bt
```

在 `cmdline.txt` 单行末尾追加（配合 `dwc2` 做 USB gadget 串口）：

```
modules-load=dwc2,g_serial
```

要把 GPIO14/15 从"登录控制台"释放出来给设备通信，两个办法：
- 改 `cmdline.txt`：删掉 `console=serial0,115200`，只留 `console=tty1`；
- 或系统内 `sudo raspi-config` → Interface → Serial → **关闭 login shell、保留 hardware enabled**（推荐，改的是 `/boot/firmware/cmdline.txt` 等效项）。

其他常用开关（默认关闭，需要时取消注释）：

```ini
dtparam=i2c_arm=on      # I2C1（GPIO2/3）
dtparam=spi=on          # SPI0（GPIO7-11）
dtparam=i2s=on          # I2S 音频
```

---

## 6. macOS 上的操作备忘

```bash
# 看分区结构
diskutil list disk2

# 只读挂载 ext4 根分区（需 brew install ext4fuse + macFUSE）
sudo ext4fuse /dev/disk2s2 /tmp/rootfs -o allow_other

# 整卡备份（备份成单文件镜像，最稳）
sudo dd if=/dev/rdisk2 of=~/Desktop/pi-zero-w-$(date +%Y%m%d).img bs=4m

# 把备份写回另一张卡（注意确认目标盘符，别写错盘）
sudo dd if=pi-zero-w-20261227.img of=/dev/rdisk2 bs=4m conv=sync
```

**安全弹出**：改完 `config.txt` 一定先 `diskutil eject /Volumes/bootfs` 再拔卡，FAT32 掉电容易损坏分区表。

---

## 7. 一句话总结

不是新卡、不是 64 位系统、配置没改过 —— 这是一张**开箱即用但仍是出厂状态的 32 位 Raspberry Pi OS Lite 卡**，直接插上 Zero W 就能起，要玩 UART/I2C/USB gadget 之前，先把第 5 节那几行改掉。
