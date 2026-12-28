
# 中国联通光猫监控用户情况调研

#### 国内光猫监控用户的信息最新调查，以实际代码分析。目前手头上是：有创维代工的中兴光猫，规格如下
    SoC	ZTE ZX279127S
    CPU 架构	ARM Cortex-A9
    CPU 主频	约 1 GHz
    内存	256 MiB DDR
    NAND Flash	Micron MT29F2G01ABAGDSF
    NAND 容量	256 MiB（2 Gbit）
    NAND Page2048 字节
    NAND OOB	128 字节
    NAND 擦除块	128 KiB
    启动方式	SPI NAND 启动
    U-Boot 版本	2013.04-svn156259
    Linux 内核	4.1.25+
    Linux 构建环境	Buildroot 2017.05
    串口波特率	115200
#### 这台光猫用的是开源软件busybox套壳的，且套壳之后进行了封闭删减，以及剔除设备购买用户操作的处理，它的核心业务如下
    cspd(2.2M)、httpd(1.2M)、voip(1.7M)、telnetd、vsftpd、smbd/nmbd
#### 它包含了以下几大模块，其中的plugin_data模块之前被人证实获取用户信息的行为
     0x000000000000-0x000010000000 : "whole flash"
     0x000000000000-0x000000200000 : "u-boot"
     0x000004800000-0x000004c00000 : "parameter tags"
     0x000000200000-0x000002200000 : "kernel0"
     0x000005400000-0x000005800000 : "middleware"
     0x000004c00000-0x000005400000 : "usercfg"
     0x000002200000-0x000004200000 : "kernel1"
     0x000004200000-0x000004800000 : "others"
     0x000005800000-0x000005c00000 : "wlan"
     0x000005c00000-0x000005e00000 : "phoneapp"
     0x000006000000-0x000007e00000 : "osgi"
     0x000009c00000-0x000010000000 : "plugin_data"
     0x000007e00000-0x000009c00000 : "osgi1"
     0x000005e00000-0x000006000000 : "phoneapp1"   
#### 这里看的是u-boot和kernel1。注意看它有两个kernel，实际验证下光猫启动用的是kernen1。u-bbot启动引导程序是光猫里最高权限的存在，而kernel是内核级的程序，所以这两个是重点关注的对象，经过实测内核虽然经过修改是比较干净的，但问题就出来通过传参内核启动的rootfs里面有大量的后门程序。
#### 首先看启动引导程序u-boot,它包含了三条后门通道
 ##### 一、U-Boot 层（u-boot.bin，1.5MB）

🔴 调试解锁后门

1. unlock [addr]：通过 X-Modem 下载 unlock 文件，解锁 Debug 模式（UART unlock OK !!!）。

2. debug_kernel.bin：内核解锁文件（提示：Please input "debug_kernel.bin" for unlock）。

3. debug_uboot.bin：检查/备份 AES 密钥的调试文件。

4. debug_bootloader.bin：检查/备份 AES 密钥的调试文件。

🔴 安全启动（Safe Boot）密钥管理 —— 完整 SWS 命令组

saeskey/sbaeskey（设 AES 密钥）、senable/sprotect（启用/保护）、awprotect/arprotect/bwprotect/brprotect（密钥读写保护）、taeskey/ubaeskey（测试/切换密钥）、swsfmd（切换安全模式）、sjprotect（CPU JTAG 保护）、efuseinfo（读 efuse）、submpasswd/ssfpassword（菜单密码，最大 16 字节）

🟠 身份/序列号

- snumber -set <SN> —— 任意修改设备序列号（绕过 SN 绑定/认证）

🟠 刷写/升级通道

- mtddebug —— mtd read/erase/write 任意分区
- downver —— TFTP 刷写 boot/kernel/rootfs/osgi/phapp（全分区可刷）
- mcupg —— 组播升级（do_mcupg，启动时自动 multi upgrade check）
- bootk —— TFTP 下载内核并启动
- fr/fw —— FPGA 寄存器读写

🟡 创维私有通道

- sky_bakeup_info + SKYWORTH_MAGIC_BACKUP（magic 命令通道，sky: get magic cmd is [%s]）
##### 2.内核层，内核层相对于启动引导层比较干净，它主要是通过ioctl//proc 接口来控制光猫和用户信息

1. SKYWORTH_MAGIC_BACKUP（来源：vmlinux）：创维 magic 命令，用于切换特殊 Flash 表。

2. /proc/skubootenv（来源：vmlinux）：创维 Boot 环境变量节点，可读取 recoveredcfgver。

3. /proc/ffe（来源：ffe.ko）：快速转发引擎（FFE）调试节点。执行 echo 0 > /proc/ffe/ffe_entry_remove 可修改转发规则。

4. /proc/xxx/gpon、/proc/xxx/epon（来源：plat-zxylzb_12x.ko）：PON 模式读写节点。

5. g_debug_mode（来源：netdriver.ko）：网络驱动调试开关。
###### 然而通过传参内核的用户态里面包含东西就有点多了
三、用户态层（rootfs，initramfs 内）明确后门
1. cspd：调用 system("sidbg 1 DB printall 1")，全量 Dump 配置库。触发条件：regioncode=0 或 GetTagParam 失败。
2. telnetd：存在 Emergency Telnet 机制。根据描述，特定 UDP 魔术包可触发临时 Telnet 服务，涉及 LAN 来源地址、WAN 侧临时开放及 30 秒窗口。无需认证的说法仍需结合代码确认。
3. sendcmd：命令接口，提供 DB 操作，包括 p/set/save/addr/delr/reset/decry。
4. pmapidbg：PMA 调试工具。
5. sidbg：调试命令，例如 sidbg 1 DB printall 1。
6. netdebug：网络调试工具。
7. nethack：网络调试工具。
8. mtd_debug：MTD Flash 擦写调试工具。
9. factory_test：工厂测试工具。
10. upgradetest：固件升级测试工具。
11. uarttest：UART 串口测试工具。
12. 默认/硬编码凭据（待验证）
13. 系统 root：账号 root；描述为存在空盐哈希及 shadow=root，实际密码认证情况待验证。
14. Web 管理：账号 CUAdmin，口令 CUAdmin，Level=1（最高权限）。
15. Web 普通：账号 user，口令 user。
16. Telnet：账号 root，口令 Pon521。
17. 隐藏账号：root/admin/(空)；相关口令候选包括 public/admin/zxic/samba，对应关系待验证。
18. TR069：账号 cpe、rms；口令候选为 cpe、rms，远程管理端口 58000。
19. WiFi：描述的默认口令为 !@#$%12345，SSID 前缀 CU_。
20. RADIUS：描述的默认口令为 12345678。
21. VoIP H.248：InitPublicKey=0123456789ABCDEF。
其它还有：- authority.txt（逐位取反编码）—— 受限 shell bs 的 permitlist/forbidlist，反向印证存在 sendcmd 全功能命令通道
- httpd 隐藏页面：hidden_forcepush_switch.gch（强制推送开关）、gotoshop.gch（跳转商店）、tr069_updatingfinish.gch
#####  总结下就是
1. U-Boot（约 20 项）
- 最危险功能：unlock 绕过安全启动、mtddebug 任意擦写 Flash、snumber 修改设备序列号。
2. 内核（5 项，调试接口）
- 最危险功能：/proc/ffe 修改快速转发规则、Magic 命令操作特殊 Flash 表。
3. 用户态（约 30 项）
- 最危险功能：sidbg 全量 Dump 配置库、Emergency Telnet 远程 Shell、默认/硬编码凭据。
核心结论：这是一台后门面极广的设备——从 bootloader（解锁/改序列号/擦写）、到内核（调试节点）、到用户态（sidbg dump、紧急 telnet、海量默认凭据），几乎每一层都有厂商留的调试/后门通道，且大量凭据跨设备硬编码，任何一个落入攻击者手中都能远程完全控制设备。
##### 下面我们看一个实际例子：
 kernel1解压之后，释放出里面的rootfs，就大致可以看到光猫启动程序（main入口）(比较长省略版看重点)
```int main(void)
{
  int iVar1;
  char acStack_78 [15];                            // 15 字节
  for (iVar1 = 0; iVar1 < local_8c; iVar1++) {
    sprintf(acStack_78, "%s%02x", acStack_78, abStack_88[iVar1]);  // 每轮追加 2 字节
  }
    //中间省略 
  iVar1 = OSSStart(s_dbd_task_0022876c,0,0);
  if (iVar1 != 0) {
    return 0;
  }
  iVar1 = GetTagParam(0x3eb,abStack_88,0x10,&local_8c);
  if (iVar1 == 0) {
    for (iVar1 = 0; iVar1 < local_8c; iVar1 = iVar1 + 1) {
      sprintf(acStack_78,"%s%02x",acStack_78,(uint)abStack_88[iVar1]);
    }
    printf("get regioncode %s \n",acStack_78);
    iVar1 = strcmp(acStack_78,"00000000");
    if (iVar1 != 0) goto LAB_00019670;
    printf("regioncode is 0,run sidbg 1 DB printall 1 \n");
  }
  else {
    printf("get regioncode failed,run sidbg 1 DB printall 1,ret= %d\n");
  }
  system("sidbg 1 DB printall 1");
}
```
这一段代码里有一个明显的后门:
system("sidbg 1 DB printall 1")
触发条件有两条(满足任意就dump)
- GetTagParam 返回失败（tagparam 分区损坏/未烧录）
- regioncode == "00000000"（出厂/恢复出厂后区域码未配置）
危害：sidbg 1 DB printall 1 会把整个配置数据库（DevAuthInfo、
TelnetUser、MgtServer 等，含所有账号密码、LOID、TR069 凭据）
全量打印出来。这是厂商留的调试后门，regioncode 一旦回到 0（恢复出厂），
启动就自动泄露全部敏感配置。
regioncode=211（湖北），所以正常不触发——但这不影响它是后门。
另外一个就是变量acStatck_78
- local_8c 是 GetTagParam 返回的字节数，上限是传入的 0x10（16）。
- 每个字节转 2 个 hex 字符，regioncode 一旦超过 7 字节，写出的字符串就超过 15 字节 → 栈溢出。
- 另外 sprintf 的源和目标重叠（acStack_78 同时作 %s 和写入目标）本身是未定义行为。
熟悉CVE的都知道，这个栈溢出可以提权root控制整台光猫。


     
