# 多协议边缘采集网关 · 项目执行文档

## 一、项目介绍

### 1.1 项目定义

在 Raspberry Pi Zero W 上用 Buildroot 自建最小嵌入式 Linux 系统，自写 SPI-CAN / I2C 字符设备驱动，C 实现采集守护进程（epoll + 共享内存环形队列 + Modbus RTU 主站），通过 MQTT 上报并支持断网缓存、硬件看门狗、A/B 双分区 OTA，最终交付一个有实测数据的开源仓库。

### 1.2 硬件与运行环境

| 项 | 配置 | 用途 |
|---|---|---|
| 主控 | Raspberry Pi Zero W（BCM2835 / 512MB，armhf） | 目标板 |
| 温湿度 | SHT30 模块（I2C） | 本地采集源 |
| CAN | MCP2515 + TJA1050 SPI-CAN 模块（5V 供电，板载 120Ω 终端电阻）；配 1 片 **8 通道双向电平转换器**（TXS0108E，3.3V↔5V） | CAN 报文收发 |
| RS485（Pi 侧） | 3.3V 的 SP3485 / MAX3485「自动收发」模块；阶段 2 换带 DE/RE 引脚的手动模块 | Modbus RTU 物理层，接 GPIO14/15（ttyAMA0） |
| RS485（PC 侧） | USB-RS485 转换器 | 与从站模拟器对接 |
| 调试串口 | USB-TTL 串口线 | 内核启动日志 console |
| 存储 | 16GB TF 卡（掉电测试用工业卡或做好 overlay 保护） | 启动与 A/B 分区 |
| 主机 | 平板 Debian 13（ARM 宿主，交叉编译；`uname -m` 确认 aarch64 还是 armv7l）、Mac / 平板（从站模拟器）、上位机（Mosquitto） | 构建、模拟、数据接收 |
| 网络通道 | USB Gadget `g_ether`（usb0 固定 192.168.7.2/24，主机 192.168.7.1）+ WiFi（wpa_supplicant） | SSH / SCP / MQTT 上行 |

**Modbus 从站来源**：Mac 或平板运行 `pymodbus` 多从站模拟器，一次模拟地址 1–8、数据动态变化，经 RS485 与 Pi 对接。

### 1.3 系统架构

```
                        ┌──────────────────────── Pi Zero W (BCM2835 / 512MB) ────────────────────────┐
   SHT30 温湿度 ──I2C──▶│  I2C 字符驱动 ─┐                                                          │
   MCP2515 CAN ──SPI──▶│  SPI 字符驱动 ─┼─▶ /dev/gw_xxx ──▶ 采集守护进程 (C)                       │
   RS485 从站 ──RS485──▶│  ttyAMA0 / Modbus RTU 主站轮询 ─┘       ├─ epoll + 线程池                  │
  (PC 端多从站模拟器)   │                                        ├─ 共享内存环形队列（无锁/双缓冲）  │
                        │                                        ├─ 协议解析（自定义帧 + CRC16）      │
                        │                                        ├─ Modbus TCP 从站（502）            │
                        │                                        └─ 本地离线队列（掉网缓存）          │
                        │                                                  │                          │
                        │                                    MQTT 上行 ◀────┘   （WiFi 或 g_ether 走 USB 网卡）
                        │                                                  │
                        │  systemd 服务 + 日志轮转 + bcm2835 硬件看门狗      ▼
                        │  A/B 双分区 OTA（SHA256 校验 + 启动计数回滚）   上位机 / Mosquitto
                        └────────────────────────────────────────────────────────────────────────────┘
```

### 1.4 已选定的技术选型

| 层次 | 选型 |
|---|---|
| 构建系统 | Buildroot（基于 `raspberrypi0w_defconfig` 改自定义 defconfig；aarch64 宿主下用**内部工具链 glibc**，见 W1 第 2 步）+ 平板侧宿主构建依赖，systemd init |
| 内核 | 官方内核 `bcmrpi_defconfig`，只改必要 CONFIG 并逐项记录 |
| 驱动 | 自写 SPI-CAN 字符设备驱动（中断接收、并发保护、sysfs 参数、ID 过滤、周期发送、总线负载与错误帧统计）+ 设备树 overlay；I2C 传感器驱动先 i2c-dev 用户态、再内核驱动两版 |
| 电平适配 | MCP2515 模块 5V 供电，SPI + INT 经 TXS0108E 双向电平转换后接 Pi 3.3V GPIO，模块 VCC 取 Pi 的 5V 引脚 |
| 采集进程 | C：epoll + 线程池 + 单生产者单消费者共享内存环形队列（内存屏障/原子、双缓冲）+ 自定义帧 CRC16 解析 |
| 工业协议 | Modbus RTU 主站（8 从站，ttyAMA0 / PL011）+ Modbus TCP 从站（502，多客户端并发） |
| 上行 | MQTT + 断网本地队列 + 重连补齐 + 心跳保活，时间由 RTC/NTP 校准 |
| 可靠性 | systemd 服务化 + 日志轮转 + bcm2835 硬件看门狗；只读 rootfs + overlayfs |
| 升级 | A/B 双分区 OTA：`cmdline.txt` 切 `root=PARTUUID`，SHA256 校验 + 启动计数回滚 |
| 串口分配 | `dtoverlay=disable-bt` 抢回 PL011（ttyAMA0）独占 Modbus；console 不占用该串口 |
| 观测工具 | `candump`/`cansend`、`ip -details -statistics link show can0`、perf、strace；逻辑分析仪（SPI 时序，公司可借则抓，无则跳过该项） |

### 1.5 交付物

开源仓库需包含：

1. Buildroot 配置与 external tree、内核 CONFIG 改动清单及理由。
2. SPI-CAN 字符设备驱动源码、设备树 overlay、sysfs 接口说明；I2C 用户态/内核态两版实现与对比。
3. 采集守护进程源码、Modbus TCP 从站实现、PC 端 `slave_sim.py` 模拟器、Pi 端 C 验收脚本。
4. 实测数据：1kHz 压测、8 从站轮询、拔网 30 分钟、50 次随机掉电、72h 压测、冷启动优化前后对比表。
5. 故障注入记录：7 类场景各一份日志/截图。
6. README：架构图、时序图、3 个真实 bug 复盘。

### 1.6 执行节奏

共 8 周（W1–W6 为主体，W7–W8 为缓冲），每周末 6–8 小时。W2、W3 按经验各会拖一周，缓冲周用于补齐前六周未完成的验收项。

---

## 二、执行步骤

### W1 · 构建系统与最小系统启动

**目标**：Buildroot 交叉构建出第一版镜像，打通 console、网络与 SSH，取得镜像体积与启动耗时基线。

**步骤**

1. 主机（平板 Debian 13，ARM 宿主）装宿主构建依赖：
   ```bash
   sudo apt update
   sudo apt install -y build-essential libncurses-dev git \
     wget curl file bc cpio unzip rsync gawk bzip2 perl patch
   ```
   - 平板虽同为 ARM，但与目标 Zero W 的 ARMv6 + VFPv2 不兼容：aarch64 差位宽，armv7l 差 CPU 变体与浮点 ABI（VFPv3 vs VFPv2），**因此仍是交叉编译**，平板自带 gcc 不能直接用。
   - **不要装 `crossbuild-essential-armhf`**：它提供的是 ARMv7 + VFPv3 的 `arm-linux-gnueabihf-*`；Buildroot 手册明确不支持用发行版工具链作目标工具链，更是编不出 Zero W 能跑的 ARMv6 代码。
   - 目标交叉工具链由 Buildroot 构建（aarch64 宿主下用内部工具链从源码编译 glibc，见第 2 步说明），无需 apt 安装；以后自写 C 程序/内核模块统一复用 `output/host/bin/arm-linux-gnueabihf-gcc`。
2. 取 Buildroot 并生成默认配置（**用普通用户 `username` 执行，不要 `su` 到 root**；root 只用于第 1 步装依赖和第 3 步 `dd` 烧卡）：
   ```bash
   # Buildroot 源码放在项目仓库外的独立构建目录，不提交进项目仓库
   mkdir -p ~/work && cd ~/work
   git clone -b 2026.11 --depth 1 https://github.com/buildroot/buildroot.git
   cd buildroot
   make raspberrypi0w_defconfig     # 仅作参考基线，直接编译会有问题，见下方说明
   ```
   - **⚠️ aarch64 宿主的 Bootlin 陷阱（实测，务必看）**：2026.11 的 `raspberrypi0w_defconfig` 默认 `BR2_TOOLCHAIN_EXTERNAL_BOOTLIN_ARMV6_EABIHF_GLIBC_STABLE=y`，但 `BR2_TOOLCHAIN_EXTERNAL_BOOTLIN` 在 Kconfig 里有 `depends on BR2_HOSTARCH = "x86_64"`——**Bootlin 预编译工具链只在 x86_64 宿主提供**。平板是 aarch64，直接 `make raspberrypi0w_defconfig` 时该选项不可见，Kconfig 会静默回退到 `Custom toolchain + uClibc + 空路径`，导致 systemd 因 `depends on BR2_TOOLCHAIN_USES_GLIBC` 消失、且根本没法编译。
   - **正确做法：用自定义 defconfig 走内部工具链 glibc**（Buildroot 从源码编译 ARMv6 交叉 gcc+glibc，不限宿主架构）：
     ```bash
     # 把下面的精简 defconfig 存为 configs/pi_gateway_defconfig
     make pi_gateway_defconfig      # 自动解析依赖展开为完整 .config
     make menuconfig                # 可选：复核；不要再动 Toolchain
     ```
     已验证的精简 defconfig 存在项目仓库 `configs/pi_gateway_defconfig`，复制到 `~/work/buildroot/configs/` 后 `make pi_gateway_defconfig` 即可展开（上方 `make savedefconfig` 后 `BR2_TOOLCHAIN_BUILDROOT_GLIBC=y` 因是默认值被省略，展开仍是 glibc，已闭环验证）。核心是把工具链段改为 `BR2_TOOLCHAIN_BUILDROOT_GLIBC=y` + `BR2_KERNEL_HEADERS_6_12=y`，去掉 `BR2_TOOLCHAIN_EXTERNAL` 与 Bootlin 项。内部工具链首次编译需额外编 gcc/glibc/binutils，耗时会比外部工具链更长。
   - **menuconfig 操作**：方向键移动，`Enter` 进子菜单/切换，`Y`/`N`/空格勾选排除，`Esc Esc` 返回，按 `/` 输入 `BR2_*` 符号名可直接搜索跳转（最省事），`F4` 展开全部项；连按两次 `Esc` 退出时选 `Yes` 保存回 `.config`，再 `make savedefconfig` 把精简 defconfig 存进外部树 `configs/`。
   - **不要 su 到 root 执行**：root 下 `~` 会变成 `/root`，源码落到 `/root/work`，普通用户进不去，且 `output/` 全是 root 属主文件、构建脚本以 root 运行有风险。若已误放 `/root/work/buildroot` 且尚未编译，退回普通用户重新 clone 最干净；或 `mv` 到 `/home/username/work/` 后 `chown -R username:username`。
   - **版本固定**：clone 用 `-b <tag>`（这里取 2026.11），不要用滚动 `master`，并把版本号写进 README 保证可复现。
   - **Buildroot 本体不入库**：它是上游构建工具，源码 + `dl/` 下载缓存 + `output/` 编译产物动辄数 GB；项目仓库只放自己的 `BR2_EXTERNAL` 外部树（configs/、package/、board/）、内核 CONFIG 改动清单、驱动与守护进程、实测数据、文档，通过 `make BR2_EXTERNAL=<外部树路径>` 关联，`.config` / `dl/` / `output/` 均不提交。
   必须确认/调整的配置（对应 `BR2_*` 符号，便于 savedefconfig 核对）：
   - **Toolchain 用内部工具链 glibc**：`BR2_TOOLCHAIN_BUILDROOT_GLIBC=y` + `BR2_KERNEL_HEADERS_6_12=y`（不设 `BR2_TOOLCHAIN_EXTERNAL`、不设 Bootlin）。这是 aarch64 宿主下 systemd 能出现的唯一常规路径；**不要**留 `Custom toolchain + uClibc`（空路径），也不要指向平板 `/usr/bin/arm-linux-gnueabihf-gcc`。
   - `BR2_INIT_SYSTEMD=y`（init 选 systemd，替换默认 busybox init；依赖已满足，但会增大 rootfs 约 10–20MB）；
   - `BR2_TARGET_GENERIC_GETTY_PORT="ttyAMA0"`（systemd 下 getty 默认 console，改为 Zero W 调试串口，配合 `console=serial0,115200`）；
   - WiFi：`BR2_PACKAGE_WPA_SUPPLICANT=y` + `BR2_PACKAGE_WPA_SUPPLICANT_CLI=y` + `BR2_PACKAGE_WPA_SUPPLICANT_PASSPHRASE=y`（NL80211 默认开，内核需含 brcmfmac；若路由 WPA3-only 再开 `BR2_PACKAGE_WPA_SUPPLICANT_WPA3=y`，会拉 openssl 增大体积）；
   - SSH：`BR2_PACKAGE_DROPBEAR=y`（推荐，约 300KB；openssh 更大且依赖 openssl，不利于 64MB）；
   - 确认 `BR2_PACKAGE_BLUEZ5_UTILS` 不选（defconfig 默认就没开；蓝牙关掉，把 PL011 让给 Modbus）；
   - 裁剪：`BR2_OPTIMIZE_S=y`、`BR2_ENABLE_LOCALE_PURGE=y`、精简 busybox applet、不装 X11/Qt/python3；
   - **关掉 systemd 的 hwdb**（`# BR2_PACKAGE_SYSTEMD_HWDB is not set`）：默认 `y` 会装 13.2M 的 `hwdb.bin` + 约 9.5M 的 `hwdb.d/*.hwdb`，是 rootfs 超 64MB 的主因；Zero W 上设备固定（brcmfmac、MCP2515、SP3485），关掉几乎无影响，官方 help 也写明可省数 MB 并加快首次启动；
   - **<64MB 的度量口径**：`BR2_TARGET_ROOTFS_EXT2_SIZE="120M"` 是 ext4 镜像的分区容量（`ls -lh output/images/rootfs.ext4` 恒显示 120M），不是实际内容；验收应量 `du -sh output/target` 的实际内容 <64MB。分区容量保持 120M 以给 W6 的 A/B OTA 和日志留余量，不要为了凑数字改成 64M（内容超了 genimage 会失败）。
3. 交叉编译并烧卡（全程在平板上做，不在 Pi 上编；首次含内部工具链从源码编译 gcc/glibc/binutils，预留 3–5 小时）：
   ```bash
   cd ~/work/buildroot
   make -j6 2>&1 | tee build.log      # 推荐 -j6；OOM 则降 -j4/-j2 重跑
   ls -lh output/images/sdcard.img
   lsblk                              # 确认 TF 卡设备名，别写错盘
   sudo dd if=output/images/sdcard.img of=/dev/<TF卡> bs=4M status=progress conv=fsync
   ```
   - **编译结果检查（烧卡前先做）**：
     ```bash
     cd ~/work/buildroot
     tail -20 build.log                         # 末尾应干净回到 shell 提示符，收尾在 genimage writing MBR
     grep -iE 'error:|\*\*\*|killed' build.log   # 无实质报错；脚本里带 || true 的 "ERROR:" 防御检查不算
     ls -lh output/images/sdcard.img            # 镜像存在，约 150M（boot 32M + rootfs 120M）
     du -sh output/target                       # rootfs 实际内容，<64MB 验收看这个
     fdisk -l output/images/sdcard.img          # 分区表：boot 32M FAT(0x0c) + rootfs 120M ext4(0x83)，MBR 签名 55 aa
     ```
     - **判定成功**：日志完整走到 `Executing post-image script` → `genimage ... writing MBR` 并回到提示符，无 `make: ***` / `Error` 中断，且 `sdcard.img` 已生成、分区表正确；**最权威的验收仍是烧卡上电能出 console、能 SSH 登录**。
     - **无 root / 无 fdisk 时只读查分区表**：普通用户下 `fdisk`/`sfdisk` 可能无权限，可用 python 解析 MBR：
       ```bash
       python3 -c "
       import struct
       d = open('output/images/sdcard.img','rb').read(512)
       print('MBR:', hex(d[510]), hex(d[511]))
       for i in range(4):
           e = d[446+i*16:462+i*16]
           if e[4]:
               lba, sec = struct.unpack('<II', e[8:16])
               print(f'分区{i+1}: type=0x{e[4]:02x} size={sec*512/1048576:.1f}MiB')
       "
       ```
     - **本次实测参考**（2026.11 + 内部工具链 glibc，首次编译成功）：`sdcard.img` 153M，`output/target` **79M**（尚未过 64MB 线，systemd 的 udev hwdb 占大头，见第 6 步优化），分区 boot 32MiB + rootfs 120MiB。
   - **并行度与内存**：平板 8 核、物理内存 7.3Gi、swap 3Gi（`swappiness=100`）。内存瓶颈在内部工具链阶段，单个 `cc1`/`ld` 可吃 0.3–1G，按每作业 0.5–1G 估：`-j4` 峰值 2–4G 最稳，`-j6` 峰值 3–6G 为推荐（关掉其他任务后约 5–6Gi 物理可用 + 2.1Gi swap 可用），`-j8` 峰值 4–8G 可试但 gcc 阶段有 OOM 风险。**不要直接用 `-j$(nproc)`**；若报 `Killed` / `fatal error: Killed signal terminated` 即 OOM，降到 `-j6`/`-j4` 重跑。
   - **日志与断点续编**：`tee build.log` 便于出错时 `tail -50 build.log` 排查；`make` 天然增量，中断或 OOM 后直接重跑会接着编，已编好的包不会重来。保留 swap 不要关。
   - **改配置后的增量重编**：只改某个包的选项（如关 `BR2_PACKAGE_SYSTEMD_HWDB`）时，工具链、内核、其他包全部命中缓存不重编，只需 `make <pkg>-reconfigure && make -j6`（如 `make systemd-reconfigure && make -j6`），十几分钟级；只有改工具链/内核/全局项才需要 `make clean` 全量重建（数小时）。**注意**：仅改 `.config` 后直接 `make` 不会自动重新 configure 已编译的包，必须显式 `<pkg>-reconfigure` 才生效。
   - **烧卡**：`dd` 需 root（这台平板 sudo 被拦，在 root 终端执行）；`of=` 务必用 `lsblk` 核对过的 TF 卡设备名，写错盘会毁数据。
4. boot 分区配置：
   - `config.txt` 末尾：`enable_uart=1`、`dtoverlay=disable-bt`、`dtoverlay=dwc2`。
   - `cmdline.txt` 保持**单行**，末尾追加 `modules-load=dwc2,g_ether`；调试期 console 用 `console=serial0,115200`（USB-TTL 接 GPIO14/15，pin 8/10/6，只接三根、不接电源）。
   - `firstrun.sh` 若需开机自动配置，必须 LF 行尾、无 BOM，并在结尾自毁、摘掉 `systemd.run` 参数。
5. 联网与登录：
   - **串口验证（先做，能看到完整启动日志）**：USB-TTL 接 pin 8(GPIO14 TXD)→RX、pin 10(GPIO15 RXD)→TX、pin 6→GND，3.3V、不接电源；`picocom -b 115200 /dev/ttyUSB0`（普通用户需先入 `dialout` 组：`gpasswd -a username dialout` 后重新登录，或用 `sudo`），退出按 `Ctrl+A` 再 `Ctrl+X`。上电应见 `buildroot login:`，root 默认空密码登录；CH340/CH341 若没生成 `/dev/ttyUSB0`，用 `dmesg -w` 查枚举是否超时（`error -62`，多为经过 USB Hub / 线材 / 供电问题，换直插口）。
   - `g_ether`（USB 网卡 SSH）：Pi 侧在串口登录的 `#` 下执行
     ```bash
     ip addr add 192.168.7.2/24 dev usb0
     ip link set usb0 up
     ```
     主机侧虚拟网卡（Debian 下形如 `enx...`，先 `ip link` 确认）配 `192.168.7.1/24`：
     ```bash
     sudo ip addr add 192.168.7.1/24 dev <主机USB网卡>
     sudo ip link set <主机USB网卡> up
     ping -c 3 192.168.7.2
     ssh root@192.168.7.2
     ```
     平板侧推荐用一键脚本 `sudo /home/username/Desktop/zeng/rpi-usb-eth.sh`：按 USB 硬件指纹 `VID:PID=0525:a4a2`（Linux-USB Ethernet/RNDIS Gadget）精准识别 Pi gadget 网卡，不依赖 NetworkManager 活动连接名；幂等配置 `192.168.7.1/24`、不设默认网关，并做 down/up + 清 ARP 以自愈链路挂起。支持 `sudo WAIT_SEC=30 ./rpi-usb-eth.sh` 延长枚举等待、或 `sudo ./rpi-usb-eth.sh <设备名>` 手动指定。注意 `g_ether` 每次启动 MAC 随机、平板接口名 `enx<MAC>` 会变，故不要写死接口名；Pi 侧 `usb0` 名固定，`usb0.network` 稳定。
     `dropbear.service` 已随 systemd 启动。**默认 root 是空密码**（`BR2_TARGET_GENERIC_ROOT_PASSWD=""`，`/etc/shadow` 为 `root::::::::`）：串口 `getty` 允许空密码直接登录，但 **dropbear 默认拒绝空密码登录**，所以 SSH 输任意密码都会 `Permission denied`。用已可用的串口登录后执行 `passwd root` 设一个密码，再用该密码 SSH；或改用密钥认证（把主机公钥写入 Pi 的 `/root/.ssh/authorized_keys`）。若想固化进镜像，则在 defconfig 设 `BR2_TARGET_GENERIC_ROOT_PASSWD="<密码>"` 后重编。
   - **host key 变更警告**：同一 IP `192.168.7.2` 每次重烧镜像后 dropbear 会生成新主机密钥，与平板 `~/.ssh/known_hosts` 旧记录冲突，报 `REMOTE HOST IDENTIFICATION HAS CHANGED`。执行 `ssh-keygen -R 192.168.7.2` 清除旧记录后重连（首次问 `yes/no` 输 `yes`），属正常现象非安全攻击。
   - WiFi（**已固化进镜像，见下方「W1 最终固化方案」**；以下为现场临时改 SSID/密码的命令）：`wpa_passphrase "SSID" "密码" > /etc/wpa_supplicant/wpa_supplicant-wlan0.conf`，`chmod 600`，`systemctl restart wpa_supplicant@wlan0.service`。注意 Zero W 缺 `brcmfmac43430-sdio.*` 固件时 `wlan0` 起不来，固件已由 overlay 固化。
6. 记录基线：rootfs 实际内容大小（`du -sh output/target`）、`sdcard.img` 大小（`ls -lh`）、冷启动耗时（Pi 上 `dmesg | tail -1` 末尾 `[ x.xxx]` 秒数；Buildroot 默认没装 `systemd-analyze`），后续所有优化都以这三个数字为对照。

**验收**：镜像能启动、能 SSH 登录、rootfs 实际内容 `du -sh output/target` <64MB；基线数字已写入记录文件。

**易踩坑**
- 平板同为 ARM 就误以为能本地编译或把 Toolchain 指到 `/usr/bin/arm-linux-gnueabihf-gcc`：ARMv7/VFPv3 的代码在 Zero W 的 ARMv6/VFPv2 上会 SIGILL，必须用 Buildroot 交叉工具链（aarch64 宿主下为内部工具链 glibc）。
- aarch64 宿主直接用官方 `raspberrypi0w_defconfig`：其 Bootlin 外部工具链限定 `BR2_HOSTARCH = "x86_64"`，在 ARM 宿主上会静默回退为 `Custom + uClibc`，导致 systemd 消失、编译失败；必须用自定义 defconfig 改用内部工具链 glibc。
- Buildroot 里漏开 `wpa_supplicant` / `wpa_passphrase`，第一次 WiFi 必连不上。
- Zero W 只有 2.4GHz；路由 WPA3-only（SAE）协商不上；`country=CN` 必须设。
- `cmdline.txt` 必须是单行，换行会让 `modules-load` 变无效参数。
- `firstrun.sh` 用了 CRLF 会 `bash^M` 失败；脚本结尾不自毁会反复重启死循环。
- 主机没出现新网卡：先查是不是充电线、是否插在 PWR IN 口、`dtoverlay=dwc2` 是否生效。

#### W1 最终固化方案（免手工配置，OTA 后直接用）

**目标**：把 W1 调试期手工改的所有配置全部固化进 Buildroot 镜像，烧卡后/OTA 换 rootfs 后开箱即用，不再逐项手敲命令。

**为什么 OTA 后不丢**：W5 的 A/B OTA 只替换 rootfs 分区，boot 分区的 `config.txt`/`cmdline.txt` 只烧一次、OTA 不碰；rootfs 内的固件、静态 IP、root 密码、WiFi 服务则随每次新 rootfs 一起升级。因此全部固化后，升级完直接可用。

**固化清单（对应文件与 Buildroot 机制）**

| 项 | 固化位置 | 机制 |
|---|---|---|
| WiFi 固件（4 文件 ~428KB） | `board/raspberrypi0w/rootfs-overlay/usr/lib/firmware/brcm/`：`brcmfmac43430-sdio.bin`（410K）、`.clm_blob`（4.7K）、`.raspberrypi,model-zero-w.txt`、`.txt`（874B，NVRAM 匹配 DTB compatible） | `BR2_ROOTFS_OVERLAY` |
| `config.txt` | `board/raspberrypi0w/config_0w.txt` 末尾：`dtoverlay=disable-bt`、`enable_uart=1`、`dtoverlay=dwc2`（替换默认 `miniuart-bt`） | `BR2_PACKAGE_RPI_FIRMWARE_CONFIG_FILE` |
| `cmdline.txt`（单行） | `board/raspberrypi0w/cmdline.txt`：`root=/dev/mmcblk0p2 rootwait console=tty1 console=ttyAMA0,115200 modules-load=dwc2,g_ether` | `BR2_PACKAGE_RPI_FIRMWARE_CMDLINE_FILE` |
| `usb0` 静态 IP | `overlay/etc/systemd/network/usb0.network`：`[Match] Name=usb0` / `[Network] Address=192.168.7.2/24` | systemd-networkd 开机自动配，免 `ip addr add` |
| `wlan0` DHCP | `overlay/etc/systemd/network/wlan0.network`：`[Match] Name=wlan0` / `[Network] DHCP=yes` | systemd-networkd |
| WiFi 自动连接 | `overlay/etc/wpa_supplicant/wpa_supplicant-wlan0.conf`（`country=CN`，SSID `zeng333` / PSK `88888888` 临时凭据，chmod 600）+ 启用 `wpa_supplicant@wlan0.service` 的 wants 软链 | overlay systemd 单元 |
| root 密码 | `BR2_TARGET_GENERIC_ROOT_PASSWD="$$6$$pi0wgateway$$a6y..."`（`password` 的 SHA-512 哈希，权限 600 不暴露明文） | skeleton finalize |

**defconfig 关键增补**（项目仓库 `configs/pi_gateway_defconfig`，同步到 `~/work/buildroot/configs/`）：
```bash
BR2_TARGET_GENERIC_ROOT_PASSWD="$$6$$pi0wgateway$$a6y./2maz3.HV0UbnlF.buINwcTEznLeJsl5aSmiyJCEPKM/jP2PrudJE/lqmgJ1jjFmHUCWZXhZ9jlzrLjL80"
BR2_ROOTFS_OVERLAY="board/raspberrypi0w/rootfs-overlay"
BR2_PACKAGE_RPI_FIRMWARE_CMDLINE_FILE="board/raspberrypi0w/cmdline.txt"
```
- **`$$` 转义坑（务必）**：Buildroot 文档规定哈希里的每个 `$` 必须写成 `$$`，否则 make 会把 `$6` 当变量展开吃掉密码。defconfig 写 `$$6$$...`，Kconfig 生成 `.config` 保持 `$$6$$...`，最终 `/etc/shadow` 落为 `$6$...`。校验命令：`openssl passwd -6 -salt pi0wgateway password` 应与去掉 `$$` 后的哈希一致。
- **固件来源**：平板 Debian `firmware-brcm80211` 包（`apt-get download firmware-brcm80211` + `dpkg-deb -x ... /tmp/fw`），`brcmfmac43430-sdio.bin` 是 `cypress/cyfmac43430-sdio.bin` 的软链目标，须 `cp -L` 解引用拷真文件；NVRAM 用 `brcmfmac43430-sdio.raspberrypi,3-model-b.txt` 内容命名成 `...raspberrypi,model-zero-w.txt` 与 DTB 匹配。
- **文件权限坑**：systemd-networkd 会忽略 group/other 可写的 `.network` 文件，必须 `chmod 644`；`wpa_supplicant-wlan0.conf` 含明文密码须 `chmod 600`；overlay 拷贝会保留权限，需在落地时就设好。
- **merged-usr 坑（实测踩过）**：Buildroot 2026.11 默认 `BR2_ROOTFS_MERGED_USR=y`，`target/lib` 是指向 `usr/lib` 的相对软链。若 overlay 里直接建 `lib/firmware/brcm/`，`target-finalize` 的 `check-merged -t overlay -u -b` 会报 `/lib should be missing, or be a relative symlink to usr/lib` 而中断编译。固件必须放在 **`usr/lib/firmware/brcm/`**（运行时 `/lib` 软链自动解析过去，路径等价），且 overlay 中不能出现实体 `lib/` 目录。校验命令：`support/scripts/check-merged -t overlay -u -b board/raspberrypi0w/rootfs-overlay`。
- **体积影响**：固件 ~428KB，rootfs 从 57M → ~57.4M，仍 <64MB 验收线。
- **增量重编**（只动 rootfs 打包与 rpi-firmware，不碰工具链/内核，几分钟级，非首次 5 小时）：
  ```bash
  cd ~/work/buildroot
  make rpi-firmware-reconfigure skeleton-init-common-reconfigure -j6
  make -j6
  ```
  烧卡后开机即自动获得：串口 console、PL011 ttyAMA0、`usb0 192.168.7.2/24`、WiFi 连 `zeng333` 并 DHCP、root 密码 `password` 可 SSH。
- **后续改 WiFi/密码**：改 `board/raspberrypi0w/rootfs-overlay/etc/wpa_supplicant/wpa_supplicant-wlan0.conf`（或重算哈希改 `BR2_TARGET_GENERIC_ROOT_PASSWD`）后增量重编；现场临时改可直接改 Pi 上对应文件后 `systemctl restart wpa_supplicant@wlan0.service`。明文凭据已进镜像，正式入库/发布前建议改用首次启动写入或独立数据分区，避免泄露。
- **平板 ping 192.168.7.2 失败排障（实测踩过）**：若 Pi 侧 `usb0` 已有 `192.168.7.2/24`、平板 `192.168.7.1/24` 与路由都正确，但 ping 报 `Destination Host Unreachable`，先看平板 `ip neigh show | grep 192.168.7.2`（`FAILED`=ARP 不通）、`ip -s link show <enx网卡>`（TX errors/dropped 增长）、`dmesg | grep -iE 'cdc_ether|WATCHDOG'`（出现 `NETDEV WATCHDOG: transmit queue 0 timed out`）。这是主机侧 cdc_ether 发包队列挂起（Pi→平板方向通常仍通），源于 USB 线缆/供电或 gadget 枚举抖动，非 IP/凭据问题。恢复：重插 USB 数据线，再跑 `sudo /home/username/Desktop/zeng/rpi-usb-eth.sh`（内含 down/up + 清 ARP）；反复出现则换数据线或换平板 USB 直插口。

---

### W2 · 内核裁剪与字符设备驱动

**目标**：在 Buildroot 内核配置（基线 `bcmrpi_defconfig`）上裁剪并加驱动；完成 SPI-CAN 字符设备驱动 + overlay + 中断 + sysfs；I2C 驱动两版；CAN 从"能收发"做到可统计。

**步骤**

1. **内核裁剪与配置固化（方案 A）**：不单独拉官方内核源码交叉编译，直接在 Buildroot 内核配置上裁剪。`make linux-menuconfig` 探索，**逐项记录改了哪些 CONFIG 及依据**（交付物之一），最终固化到 `board/raspberrypi0w/linux-w2.config`，由 `BR2_LINUX_KERNEL_CONFIG_FRAGMENT_FILES` 随镜像构建生效。详见下方「W2 内核配置固化方案」。
2. SPI-CAN 字符设备驱动（硬件接线见下方「W2 SPI-CAN 模块接线」）：
   - 字符设备注册、`/dev/gw_can` 读写接口、probe/remove；
   - 中断接收（中断上下文不能睡眠，用自旋锁；与用户态拷贝路径用互斥锁）；
   - sysfs 参数（波特率、工作模式、过滤器等）；
   - 设备树 overlay：`dtparam` / `dtoverlay` 语法，确认 SPI 片选与中断脚**避开已占用 GPIO**；`clock-frequency` 必须与模块晶振一致；
   - 逻辑分析仪抓 SPI 时序图存档（公司有设备则做，没有则跳过该项，不影响驱动与 CAN 验收）。
3. CAN 增强项：报文 ID 过滤、周期发送、总线负载统计、错误帧计数，并用下列命令对照验证：
   ```bash
   ip -details -statistics link show can0
   candump can0
   cansend can0 123#11223344
   ```
4. I2C 传感器驱动分两版：先用 `i2c-dev` 用户态读 SHT30 验证硬件与时序，再写成内核驱动；两版差异写进 README。

**验收**：`/dev/*` 可读写，`dmesg` 有预期日志；`ip -details -statistics` 能读出负载与错误帧计数；`candump` 与驱动读到的数据一致；两版 I2C 实现都能稳定读出 SHT30 温湿度。（若有逻辑分析仪，补一项 SPI 时序图与配置一致。）

**易踩坑**：overlay 语法写错不报错但设备不出现；SPI 片选/中断脚与 `dwc2`、蓝牙、`disable-bt` 相关引脚冲突；中断里调用会睡眠的接口直接 oops；**5V MCP2515 的 SPI/INT 不经过电平转换直接接 Pi 3.3V GPIO 会过压或识别不到高电平**；晶振频率与 overlay 的 `clock-frequency` 不一致会导致 CAN 波特率算错、通信不上。

#### W2 SPI-CAN 模块接线（5V 模块 + 电平转换）

市面常见 MCP2515 + TJA1050 模块为 **5V 供电**（板载 120Ω 终端电阻）。Pi Zero W 的 GPIO 是 3.3V，因此保持模块 5V 供电，在 SPI + INT 信号线上加一片 **TXS0108E 双向电平转换器**（3.3V ↔ 5V，自动方向），不换板、不改板。

**供电**：模块 VCC 取 Pi 的 5V 引脚（pin 2 / pin 4），模块 GND 与 Pi GND（pin 6）共地；TXS0108E 低压侧 VCCA 接 Pi 3.3V（pin 1），高压侧 VCCB 接 Pi 5V（pin 2 / pin 4），OE 拉高到 VCCA。

**信号接线**：

| Pi Zero 引脚 | 电平转换器低压侧 (3.3V) | 电平转换器高压侧 (5V) | MCP2515 模块 |
|---|---|---|---|
| GPIO11 (SPI0 SCLK, pin 23) | A1 | B1 | SCK |
| GPIO10 (SPI0 MOSI, pin 19) | A2 | B2 | SI (MOSI) |
| GPIO9 (SPI0 MISO, pin 21) | A3 | B3 | SO (MISO) |
| GPIO8 (SPI0 CE0, pin 24) | A4 | B4 | CS |
| GPIO25 (pin 22，任意空闲 GPIO) | A5 | B5 | INT |

- INT 脚选一个未占用 GPIO（避开 GPIO14/15 的 Modbus、GPIO17 的 RS485 DE/RE），在 overlay 里与该脚对应；中断为下降沿触发。
- **晶振频率**：到货后确认板上晶振 X1 丝印（常见 8MHz 或 16MHz），overlay 里 `clock-frequency = <8000000>` 或 `<16000000>` 须与之相等，否则 CAN 波特率算错。
- **120Ω 终端电阻**：模块已板载一只；CAN 总线两端各需一只 120Ω，两端都有板载电阻时短线可不外加，超过几米再补。
- **不要**把整板 VCC 改接 3.3V：MCP2515 支持 2.7–5.5V，但 TJA1050 必须 4.75–5.25V，3.3V 下 CAN 收发器不工作。

#### W2 内核配置固化方案（方案 A，已选定）

**为什么走 A**：W1 的内核本来就是 Buildroot 编译时一并产出的（`BR2_LINUX_KERNEL_DEFCONFIG="bcmrpi"` → zImage 7.3M + `bcm2708-rpi-zero-w.dtb`，内核 6.12.61），文档原第 1 步字面上的"交叉编译官方内核 `bcmrpi_defconfig`"Buildroot 已经在做。再并行维护一份独立内核会与 W1 镜像体系脱节，W5 的 A/B OTA 也没法同步带内核。A 把改动固化进 `configs/pi_gateway_defconfig` + `board/`，与 W1 一脉相承。

**固化机制**

| 环节 | 位置 / 命令 | 说明 |
|---|---|---|
| defconfig 唯一增补 | `BR2_LINUX_KERNEL_CONFIG_FRAGMENT_FILES="board/raspberrypi0w/linux-w2.config"` | 项目仓库与构建树两处 `configs/pi_gateway_defconfig` 均已加 |
| 变更清单 | `board/raspberrypi0w/linux-w2.config` | kernel config fragment，每条 CONFIG 变更上方写依据 |
| 构建时合并 | Buildroot `support/kconfig/merge_config.sh -m` 叠加到 `bcmrpi_defconfig` 之上 → `olddefconfig` 解依赖 | 结果落 `output/build/linux-custom/.config`，模块由 `modules_install` 自动进 target |
| 交互探索 | `make linux-menuconfig` 改完把确认项抄回 fragment | fragment 模式下以本文件为准，不留手工 `.config` 改动 |
| 双处同步 | `~/Desktop/pi/{configs,board}/` ↔ `~/work/buildroot/{configs,board}/` | 与 W1 相同的同步约定；构建树 `board/raspberrypi0w` 是软链 → `board/raspberrypi` |

**基线实测数据（裁剪依据）**：基线 `.config` 有 1468 个 `=y`、1804 个 `=m`；`output/target/usr/lib/modules/6.12.61` 装了 1800 个 `.ko.xz` 共 **26M**，而 rootfs 总计 57M（`<64MB` 验收线只剩 7M 余量）。**裁剪的最大收益就是这 26M 无关模块**，为 W3 守护进程、W4 MQTT、W5 OTA 腾出空间；`zImage` 7.3M 在 32M boot 分区里不构成压力。按目录看最大块：`drivers/media` 8.96M/376 个、`drivers/net` 8.05M/152 个、`net/netfilter` 2.48M/151 个、`sound/soc` 2.77M/87 个、集群/网络文件系统约 8M。

**第一批 CONFIG 变更清单**（完整逐项依据见 `linux-w2.config`，共 61 条生效行）：

| 组 | 内容 | 条数 |
|---|---|---|
| A 依赖内建 | 基线 `=m` 提为 `=y`：`SPI_BCM2835`、`SPI_SPIDEV`、`I2C_BCM2835`、`I2C_CHARDEV`、`CAN`/`CAN_RAW`/`CAN_BCM`/`CAN_DEV`、`OVERLAY_FS`；新增 `DYNAMIC_DEBUG=y`、`IKCONFIG=y`、`IKCONFIG_PROC=y`（板上 `/proc/config.gz` 可直接逐项核对） | 12 |
| B 文件系统 | 关 `XFS/BCACHEFS/BTRFS/OCFS2/GFS2/CIFS/NFSD/CEPH/UBIFS/MTD/NFS_FS/NETWORK_FILESYSTEMS`（保留 `NLS`，vfat 挂载要用） | 12 |
| C 硬件子系统 | 关 `MEDIA_SUPPORT`、`SOUND`、`DRM`、`BT`、`IIO`、`RTC_CLASS`、`STAGING`、`MD`；**暂不裁** `HID`/`INPUT`/`VT`（见下） | 8 |
| D 无线厂商 | 关 `WLAN_VENDOR_ATH/REALTEK/MARVELL/MEDIATEK/RALINK/TI/INTERSIL`，**只留 Broadcom**（43430 固件匹配 brcmfmac） | 7 |
| E 网络协议 | 关 `NETFILTER`、`BRIDGE`、`VLAN_8021Q`、`NET_IPVTI`、`XFRM_USER`、`NET_KEY`、`INET_AH/ESP/IPCOMP/XFRM_TUNNEL`；`IPV6` 因 systemd fixup 强制开而无法裁，见下 | 10 |
| F 调试/杂项 | 关 `LOCKDEP`、`LATENCYTOP`、`KGDB`、`SECURITY_APPARMOR`、`KALLSYMS_ALL`、`KPROBES`、`PERF_EVENTS`、`PROFILING`、`FTRACE`、`AUDIT`、`SWAP`、`LOGO` | 12 |

**保留不动**：`BRCMFMAC`/`CFG80211`/`MAC80211`/`WLAN_VENDOR_BROADCOM`/`USB_USBNET`/`USB_NET_CDCETHER`/`USB_DWC2`/`USB_ETH`（W1 的 WiFi 与 g_ether 已实测生效）、`DEBUG_FS`、`KALLSYMS`、`VT`/`INPUT`/`HID`。

**重编实测结果（2026-12-30 17:24 已编译通过并烧录）**：

| 指标 | W1 基线 | W2 裁剪后 | 变化 |
|---|---|---|---|
| `output/target` | 57M | **42M** | -15M（仍 <64MB，余量 22M） |
| `/usr/lib/modules/6.12.61` | 26M / 1799 个 `.ko*` | **9.8M / 730 个** | -16.2M / -1069 个 |
| `zImage` | 7.3M | **5.4M** | -1.9M |
| 内核符号 | `=y` 1468 / `=m` 1804 | `=y` 1157 / `=m` 716 | 约 60% 模块被裁 |

61 条生效行对照真实 `output/build/linux-custom/.config`：54 条精确符合、7 条随父项关闭从 `.config` 消失（等价 `=n`，无害）、**0 条被拉回**。

**三个坑（实测踩过，写 fragment 必须遵守）**：
- **生效行必须纯净、行尾不能带注释**。Kconfig 把 `=` 之后整段当 value，`CONFIG_X=y  # 注释` 会让值变成 `y  # 注释` 而失效；`merge_config.sh` 的 sed 用 `$` 锚定整行，`# CONFIG_X is not set  # 注释` 会被**静默忽略**。依据一律写成独立注释行放在生效行上方。
- **关父项要连带裁上游 select**。`olddefconfig` 会把被 `select` 的目标拉回 `=y`：如 `VT select INPUT`、`USB_HID select HID`、`XFRM_USER/NET_KEY/NET_IPVTI → XFRM_ALGO → XFRM`、`LOCKDEP/LATENCYTOP select KALLSYMS_ALL`、`KGDB_HONOUR_BLOCKLIST select KPROBES`、`SECURITY_APPARMOR select AUDIT`。其中 `XFRM` 是 bool 且被一串 INET 子项反复 select，孤立裁不掉，保留 `=y`；`HID`/`INPUT` 要真正裁掉得连带关 `VT`，会波及 W1 的 `console=tty1` 与 `getty@tty1.service`，故留到第二批并同步改 `cmdline.txt` 与 `post-build.sh`。
- **已选包的 Kconfig fixup 会覆盖 fragment**（实测踩过）：`package/systemd/systemd.mk` 的 `LINUX_KCONFIG_FIXUPS` 里有 `KCONFIG_ENABLE_OPT,CONFIG_IPV6`，在 `olddefconfig` 之后由 systemd 强制把 `CONFIG_IPV6` 拉回 `=y`。所以 fragment 里写 `# CONFIG_IPV6 is not set` 在 dry-run（纯 merge+olddefconfig）看不出问题，但真实构建无效。已把该行从清单移除、接受 `IPV6=y`（加 systemd 强制，不值得为它去掉 systemd）。`systemd.mk` 还会强开 `NET_NS`/`USER_NS`/`NET_SCHED`/`TMPFS_POSIX_ACL` 等，裁这些同样会被拉回。排查命令：`grep -rn 'KCONFIG_ENABLE_OPT,CONFIG_<符号>' package/*/*.mk`。

**可复现 dry-run**（不动真实 `.config`，输出重定向到临时文件）：
```bash
cd ~/work/buildroot
KCONFIG_CONFIG=/tmp/w2.config support/kconfig/merge_config.sh -m -O output/build/linux-custom \
  output/build/linux-custom/.config board/raspberrypi0w/linux-w2.config
cd output/build/linux-custom && make ARCH=arm KCONFIG_CONFIG=/tmp/w2.config olddefconfig
```

**增量重编**（只动内核与 rootfs 打包，工具链/其他包命中缓存）：
```bash
cd ~/work/buildroot
make pi_gateway_defconfig          # 关键！把 defconfig 新行同步到根 .config（见下方坑）
make linux-reconfigure -j6 && make -j6
```
- **实测踩过的坑（务必）**：只改 `configs/pi_gateway_defconfig`、直接 `make -j6` 或 `make linux-reconfigure` **不会生效**。Buildroot 编译读的是构建树根的 `.config`，不是 defconfig；不重新 `make pi_gateway_defconfig`，根 `.config` 里 `BR2_LINUX_KERNEL_CONFIG_FRAGMENT_FILES` 仍是 `""`，fragment 完全不被引用，编出来的内核与 W1 基线逐字节相同（target 57M、模块 1799 个 26M、zImage 7.3M 全不变）。第一次重编就踩了这个，串口/SSH 通只说明 W1 底线没回退，不代表裁剪生效。

**内核裁剪怎么验证（三层，从快到权威）**

1. **构建侧（最快，不用烧卡）**：
   ```bash
   cd ~/work/buildroot
   grep BR2_LINUX_KERNEL_CONFIG_FRAGMENT_FILES .config      # 必须指向 board/raspberrypi0w/linux-w2.config
   grep -E '^(CONFIG_SPI_BCM2835|CONFIG_CAN|CONFIG_DYNAMIC_DEBUG|CONFIG_IKCONFIG_PROC)=y$' output/build/linux-custom/.config
   grep -E '^(CONFIG_SOUND|CONFIG_MEDIA_SUPPORT|CONFIG_NETFILTER|CONFIG_XFS_FS|CONFIG_FTRACE)=' output/build/linux-custom/.config
   du -sh output/target output/target/usr/lib/modules        # 预期 ~42M / ~11M（基线 57M / 26M）
   find output/target/usr/lib/modules -name '*.ko*' | wc -l  # 预期 ~700（基线 1799）
   ls -lh output/images/zImage                              # 基线 7.3M
   ```
   第一行必须非空；A 组 `=y`、裁剪组 `is not set`，且 target/模块数明显下降，才算真正生效。
2. **镜像侧（确认烧的是新镜像）**：`ls -lh --time-style=long-iso output/images/sdcard.img`（时间应晚于重编），烧卡后核对 boot 分区的 zImage 与 `output/images/zImage` 一致。
3. **板上运行侧（最权威，证明跑的就是裁剪后的内核）**：
   ```bash
   uname -a                                  # 6.12.61 armv6l
   zcat /proc/config.gz | grep -E '^(CONFIG_SPI_BCM2835|CONFIG_SPI_SPIDEV|CONFIG_I2C_BCM2835|CONFIG_I2C_CHARDEV|CONFIG_CAN|CONFIG_CAN_RAW|CONFIG_CAN_BCM|CONFIG_CAN_DEV|CONFIG_OVERLAY_FS|CONFIG_DYNAMIC_DEBUG|CONFIG_IKCONFIG_PROC)=y$'
   zcat /proc/config.gz | grep -E '^(CONFIG_SOUND|CONFIG_MEDIA_SUPPORT|CONFIG_DRM|CONFIG_BT|CONFIG_NETFILTER|CONFIG_XFS_FS|CONFIG_BTRFS_FS|CONFIG_KPROBES|CONFIG_FTRACE|CONFIG_LOGO)='
   du -sh /usr/lib/modules/6.12.61; find /usr/lib/modules/6.12.61 -name '*.ko*' | wc -l
   dmesg | grep -iE 'spi|i2c|can'
   ls /dev/spidev* /dev/i2c-*                # 需设备树启用对应节点才会出现
   ```
   `/proc/config.gz` 是铁证：它直接来自当前运行内核，A 组应全部 `=y`、裁剪组应全部 `# ... is not set`（或查不到符号）；模块目录体积/数量应明显小于基线。同时复核 W1 三条底线不回退：串口 `buildroot login:`、`usb0 192.168.7.2/24` SSH、`wlan0` 连 `zeng333`。注意 `/dev/spidev*`、`/dev/i2c-*` 是否出现取决于设备树 overlay 是否启用 SPI/I2C 节点，没有节点不代表驱动没编进内核，以 `/proc/config.gz` 为准。

**板上实测验收结果（2026-12-30，17:24 镜像）**：SSH 登板后把 `/proc/config.gz` 导出与 `linux-w2.config` 逐条比对，**61/61 条全部符合（0 条被拉回）**，`=y 1157 / =m 716 / not set 1968` 与构建侧完全一致；A 组 11 项全 `=y`，裁剪组 10 项全 `# ... is not set`；`/usr/lib/modules/6.12.61` 为 **8.3M / 730 个**（基线 26M / 1799 个），`dmesg` 可见 `CAN device driver interface` / `i2c_dev` / `can: raw protocol` / `brcmfmac` 固件加载成功。W1 底线：串口 `console=ttyAMA0,115200` + `agetty` 正常、`usb0 192.168.7.2/24` SSH 正常、`wlan0` 能扫描到周边 AP（驱动链完好，仅因现场无 `zeng333` 而未关联）。

**后续步骤的固化路径（W2 第 2~4 步落地前再定）**：
- 自研 `gw_can` 驱动源码：走 `BR2_GLOBAL_PATCH_DIR="board/raspberrypi/patches"` 的 `linux/` 补丁（把 `drivers/char/gw_can/` 的 Kconfig/Makefile/.c 打进内核树），或另起 `BR2_EXTERNAL` external tree 用 `kernel-module` 包；前者与现有 defconfig 改动面更小。
- 设备树 overlay：`BR2_LINUX_KERNEL_INTREE_DTSO_NAMES` / `BR2_LINUX_KERNEL_CUSTOM_DTS_PATH` 编 `.dtbo`，配合 `BR2_PACKAGE_RPI_FIRMWARE_INSTALL_DTB_OVERLAYS=y` 进 boot 分区，再在 `config_0w.txt` 加 `dtoverlay=`；片选/中断脚须避开 `disable-bt`、`dwc2` 已占用 GPIO。
- 用户态工具包（当前均 not set）：`BR2_PACKAGE_CAN_UTILS`（`candump`/`cansend`/`canbusload`）、`BR2_PACKAGE_I2C_TOOLS`、`BR2_PACKAGE_SPI_TOOLS`。
- **路线冲突待拍板**：第 2 步自研 `gw_can` 字符设备驱动要接管 SPI 片选与中断脚，与内核 `CONFIG_CAN_MCP251X` 官方 SocketCAN 驱动互斥。当前 fragment **未启用** `CAN_MCP251X`；但第 3 步的 `ip -details -statistics link show can0` / `candump` 依赖 SocketCAN 网络设备 `can0`。若两者都要，需明确 `gw_can` 只做 `/dev/gw_can` 原始帧通道、由 `mcp251x` 提供 `can0`（此时片选/中断要给内核驱动，自研驱动改用别的片选或做纯用户态 SPI 通道），或让自研驱动自己注册 `can0`。开工第 2 步前先定这条。

---

### W3 · 采集守护进程与 Modbus RTU 主站

**目标**：epoll + 线程池 + 共享内存环形队列骨架；1kHz 采样零丢帧；Modbus RTU 主站轮询 8 个从站地址；串口半包/粘包处理。

**步骤**

1. 守护进程骨架：
   - epoll 事件循环 + 线程池（单核 512MB，线程数别开多）；
   - 单生产者单消费者共享内存环形队列，用内存屏障/原子操作、双缓冲避免锁竞争；
   - 自定义帧解析 + CRC16；
   - 1kHz 压测用「序号 + 时间戳 + 计数校验」证明零丢帧，附压测脚本与数据。
2. RS485 接线（Pi 侧用 3.3V 模块，**不要用 5V MAX485 直连 GPIO**）：

   | Pi Zero 引脚 | 模块 | 说明 |
   |---|---|---|
   | GPIO14 (TXD, pin 8) | DI | 发送数据 |
   | GPIO15 (RXD, pin 10) | RO | 接收数据 |
   | pin 1 (3V3) | VCC | 3.3V 供电（模块需支持 3.3V） |
   | pin 6 (GND) | GND | 与 PC 侧 USB-RS485 共地 |
   | 模块 A / B | PC 侧 USB-RS485 的 A / B | A 接 A、B 接 B |

   > 丝印对照（MAX3485 小板）：板上标 `TXD / RXD / EN`，其中 `TXD` 是模块输出（接 Pi 的 RXD/GPIO15）、`RXD` 是模块输入（接 Pi 的 TXD/GPIO14）——按芯片视角即 DI/RO，别按字面把 TXD 对 TXD 接反；`EN` 是板上已合并的 DE+/RE 方向脚，阶段 2 接 GPIO17。

   两阶段推进：
   - **阶段 1**：用「自动收发」模块（板上自带方向控制），先跑通协议，重点在轮询与异常处理。
   - **阶段 2**：换带方向脚的手动模块（已选定 MAX3485 模块_小板，3.3V 单向；板上已把 DE 与 /RE 合并成单个 EN 脚，见下接线表），EN 接 GPIO17，用 `ioctl(fd, TIOCSRS485, ...)` 交内核管方向；发完等 TC 标志再切收。
3. 把 PL011 抢回来（否则 mini UART 随 CPU 频率漂移会丢帧）：
   - `/boot/firmware/config.txt`：
     ```ini
     enable_uart=1
     dtoverlay=disable-bt
     ```
   - `/boot/firmware/cmdline.txt` **去掉** `console=serial0,115200`；Buildroot 侧不选 `BR2_PACKAGE_BLUEZ5_UTILS`，console 改到 USB gadget 串口（`console=ttyGS0`）。
   - 校验：
     ```bash
     ls -l /dev/serial0          # 应指向 ttyAMA0
     stty -F /dev/ttyAMA0 9600 raw -echo
     ```
   - 注意 `g_ether` 与 `g_serial` 抢同一个 UDC、不能同时生效；正式运行 Modbus 时以 `g_ether` 作网络通道，console 不再占用 GPIO14/15。
4. PC / 平板端从站模拟器（地址 1–8，数据动态变化）：
   ```bash
   python3 -m venv ~/mbvenv && source ~/mbvenv/bin/activate
   pip install "pymodbus==3.7.4" pyserial
   python -c "import pymodbus;print(pymodbus.__version__)"
   ```
   `slave_sim.py`：
   ```python
   import asyncio, math, random, time
   from pymodbus.datastore import ModbusSequentialDataBlock, ModbusSlaveContext, ModbusServerContext
   from pymodbus.server import StartAsyncSerialServer
   from pymodbus.framer import FramerType

   def make_ctx(dev_id, temp0):
       ctx = ModbusSlaveContext(
           hr=ModbusSequentialDataBlock(0, [0] * 100),   # 保持寄存器
           ir=ModbusSequentialDataBlock(0, [0] * 100),
           zero_mode=True,
       )
       ctx.store["hr"].setValues(1, [int(temp0 * 10), int(50 * 10), dev_id])  # 1温度 2湿度 3设备号
       return ctx

   ctxs = {addr: make_ctx(addr, 20 + addr) for addr in range(1, 9)}
   context = ModbusServerContext(slaves=ctxs, single=False)

   async def ticker():
       t0 = time.time()
       while True:
           for addr in range(1, 9):
               t = 20 + addr + 3 * math.sin((time.time() - t0) / 5)
               h = 50 + 5 * math.sin((time.time() - t0) / 7)
               ctxs[addr].store["hr"].setValues(1, [int(t * 10), int(h * 10), addr])
           await asyncio.sleep(0.5)

   async def main():
       asyncio.create_task(ticker())
       await StartAsyncSerialServer(
           context=context,
           port="/dev/tty.usbserial-XXXX",   # Mac；平板上是 /dev/ttyUSB0
           baudrate=9600, bytesize=8, parity="N", stopbits=1,
           framer=FramerType.RTU,
       )

   asyncio.run(main())
   ```
5. Pi 端主站实现与最小验收（C + libmodbus）：
   ```c
   /* 轮询 addr 1..8，读保持寄存器 1..3，统计成功/超时/CRC 错 */
   modbus_t *ctx = modbus_new_rtu("/dev/ttyAMA0", 9600, 'N', 8, 1);
   modbus_set_response_timeout(ctx, 0, 200000);   /* 200ms */
   modbus_set_error_recovery(ctx, MODBUS_ERROR_RECOVERY_LINK);
   modbus_connect(ctx);
   for (int addr = 1; addr <= 8; addr++) {
       modbus_set_slave(ctx, addr);
       uint16_t reg[3];
       int rc = modbus_read_registers(ctx, 1, 3, reg);
       /* rc == 3 成功；rc == -1 时按 ETIMEDOUT / EPIPE 分类计数 */
   }
   ```
6. 异常处理：
   - 对超时 / CRC 错 / N 次无响应做**分级退避重试**，日志区分错误类型，不得无限重试霸占总线；
   - 串口半包/粘包：帧超时丢弃 + 重新同步，不卡死（记录丢弃计数与恢复时间）；
   - 单个从站掉线不影响其他从站轮询。

**验收**
- 1kHz 压测丢帧 = 0，附序号/时间戳校验数据。
- 8 个地址轮询一圈 < 200ms，连续 10 分钟丢包率 0。
- 拔掉 A/B 线 → 全部超时但程序不崩，恢复后 3 秒内自愈。
- 模拟器波特率改 19200（制造 CRC 错/帧错）→ 日志能区分「CRC 错」与「超时」，且不会无限重试。
- 从 `slaves` 里删掉某地址 → 表现为「无响应」，主站按退避重试而非死等。

**易踩坑**
1. A/B 接反：现象是全部超时，第一件事就是换线。
2. 没共地：短距离能通，长了随机 CRC 错。
3. 模块电压：MAX485 是 5V 器件，5V 电平会打进 Pi 的 3.3V 引脚。
4. `console=serial0` 没删，Modbus 帧会被内核打印糊掉。
5. pymodbus 3.6 → 3.8 API 变过几次，报 `unexpected keyword argument` 先查版本，别乱改代码。
6. 终端电阻：线超过几米再考虑 120Ω，短线反而容易加出问题。

---

### W4 · Modbus TCP 从站、MQTT 上行与稳定性基础

**目标**：前半周完成 Modbus TCP 从站；后半周完成 MQTT 上行、离线队列、systemd、日志轮转、硬件看门狗。

**步骤**

1. **Modbus TCP 从站**：在采集程序里加 TCP 502 端口，把内部数据寄存器映射出去；做多客户端并发压测，确认与 RTU 主站轮询互不干扰。
2. **MQTT 上行**：接 Mosquitto（Mac / 平板），上报采集数据；实现心跳保活；时间戳用 RTC/NTP 校准，否则断网补传顺序会乱。
3. **断网本地队列**：上行断开时写本地队列，重连后按序补齐。
4. **systemd 服务化**：写 unit 文件、开机自启、失败重启；配置日志轮转（限制单文件与总占用）。
5. **硬件看门狗**：启用 bcm2835 看门狗，由独立喂狗线程/服务按周期喂狗。
6. 本阶段先执行故障注入清单中的三项（记录见 W5 汇总表）：上行断网、串口半包、从站掉线。

**验收**
- 拔网（`ifconfig wlan0 down` / 拔网线）30 分钟，恢复后数据零丢失；记录缓存条数与补齐耗时。
- systemd 服务 `kill -9` 后 5 秒内拉起、状态恢复。
- Modbus TCP 多客户端并发下，RTU 轮询周期无明显劣化。

**易踩坑**：时间戳不校准导致补传乱序；日志不轮转会把 overlay/tmpfs 写满；网络线程与采样线程抢单核 CPU，留到 W6 用优先级/亲和性处理。

---

### W5 · A/B 双分区 OTA 与故障注入总验收

**目标**：完成 A/B OTA、只读 rootfs + overlayfs、掉电测试，并把 7 类故障注入全部跑完留档。

**步骤**

1. 分区规划：boot + rootfs A + rootfs B + 数据区；`cmdline.txt` 用 `root=PARTUUID=` 指定当前启动分区。
2. 升级流程：下载/写入备用分区 → SHA256 校验 → 切 `cmdline.txt` 的 PARTUUID → 重启 → 启动计数确认成功；失败或计数超限自动回滚旧分区。
3. 只读 rootfs + overlayfs：可写层用 tmpfs，**留够 tmpfs 空间**给日志与离线队列。
4. 50 次随机掉电测试（随机时刻断电），每次记录是否可启动、数据是否完整。
5. 执行故障注入清单中剩余四项：进程被杀、主程序死循环、SD 卡写满、升级中断。
6. 汇总 7 类故障注入记录（每项都要有日志/截图）：

| 故障 | 注入方式 | 期望行为 | 记录什么 | 执行周 |
|---|---|---|---|---|
| 上行断网 | 拔网线 / `ifconfig wlan0 down` | 本地队列缓存、重连后补齐、不丢数据 | 缓存条数、补齐耗时 | W4 |
| 串口半包 | 降低波特率 / 人为截断帧 | 帧超时丢弃 + 重新同步，不卡死 | 丢弃计数、恢复时间 | W4 |
| 从站掉线 | 停从站模拟器 | 超时分级退避，不影响其他从站轮询 | 重试次数、轮询周期变化 | W4 |
| 进程被杀 | `kill -9` | systemd 5 秒内拉起 | 拉起耗时、状态恢复 | W5 |
| 主程序死循环 | 人为 `while(1)` | 硬件看门狗 15 秒复位 | 复位日志、重启后自恢复 | W5 |
| 升级中断 | OTA 到 50% 断电 | 启动计数超限自动回滚旧分区 | 回滚耗时、数据完整性 | W5 |
| SD 卡写满 | `dd` 灌满分区 | 日志轮转 + 只读根分区保护，不砖 | 告警日志 | W5 |

**验收**：50 次随机掉电零变砖；7 项故障注入全部通过并留有日志/截图；升级失败可自动回滚且数据完整。

**易踩坑**：`cmdline.txt` 切换与启动计数必须原子可靠，否则升级中断就是变砖；overlayfs/tmpfs 容量不足会在长时间断网缓存时写满。

---

### W6 · 性能优化、长稳压测与文档

**目标**：定位并解决一次真实抖动，冷启动压到 <10s，72h 压测，完成仓库文档。

**步骤**

1. 用 perf / strace 定位一次真实抖动（重点看网络线程与采样线程在单核上的争抢），调整线程优先级 / CPU 亲和，把网络线程降优先级，给出优化前后数据。
2. 启动优化：逐项裁剪服务与内核初始化，**每一步记录省了多少秒**，从约 25–30s 压到 <10s，形成优化前后对比表。
3. 72h 连续压测：记录重启次数、丢帧数、队列堆积、内存占用，要求无重启。
4. 整理 README 与仓库：架构图、时序图、3 个真实 bug 复盘（例如 SPI 中断丢包、overlayfs 写满、WiFi 掉线重连风暴）、全部实测数据与脚本、构建与烧卡说明。

**验收**：冷启动 <10s 且每步优化有数字；72h 压测无重启；README 与 1.5 交付物清单全部齐备。

---

### W7–W8 · 缓冲与验收补齐

**目标**：承接 W2、W3 的拖期，补齐前六周未完成的验收项。

**步骤**

1. 对照 W1–W6 各阶段验收条目逐项核对，列出未达标项。
2. 按 W2 → W3 → W5 → W6 的顺序补齐驱动、主站、OTA 与优化相关的遗留验收，重跑对应压测并更新实测数据。
3. 全量回归：1kHz 压测、8 从站轮询、拔网 30 分钟、50 次掉电、72h 压测、7 类故障注入，确认仓库里的数字与最终镜像一致。
