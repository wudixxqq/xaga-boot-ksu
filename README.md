# xaga (Redmi Note 11T Pro) HyperOS 2 自编译 BakaSU+SUSFS 内核

目标系统：**HyperOS 2.0.5.0 ULOCNXM（Android 14）**。
通过 GitHub Actions 构建与原厂 boot 内核逐位对齐的 GKI 内核（注入 BakaSU + SUSFS），
产出可直接 `fastboot` 刷入的 boot.img。**已实测成功开机。**

## 最终结论（TL;DR）

成品镜像来自 Actions run 的 artifact：`xaga-hos2-bakasu-susfs-boot`，刷入：

```powershell
fastboot flash boot xaga-hos2-bakasu-susfs-boot.img
fastboot reboot
```

回滚（随时可用，不清数据）：

```powershell
fastboot flash boot "E:\迅雷云盘\xaga_images_OS2.0.5.0.ULOCNXM_14.0\images\boot.img"
```

## 为什么之前所有镜像都卡 logo 循环重启（踩坑记录）

| # | 坑 | 现象 | 真相 |
| --- | --- | --- | --- |
| 1 | **KMI 基线错误** | ESK 成品(5.10.252)、旧编译(5.10.168)全部循环重启 | HyperOS 2 的 vendor_boot/vendor 里 227 个 MTK 模块按 **5.10.209-ab12292661** 的符号 CRC 编译，内核版本必须逐 commit 对齐，差一个小版本就加载失败 |
| 2 | **用 gki_defconfig 代替原厂 config** | 编译"成功"但驱动全废 | 必须从原厂 Image 的 IKCONFIG 提取全量 6724 项 config，defconfig 差异巨大 |
| 3 | **olddefconfig 时漏传 CROSS_COMPILE** | LTO/CFI/SCS/KASAN_HW_TAGS 被静默关闭，task_struct 布局改变 | 5.10 的 clang 特性探测依赖交叉目标；不传 `CROSS_COMPILE=aarch64-linux-gnu-` 时 clang 按 x86 探测，所有安全/ABI 选项无声降级。这是"完美源码也开不了机"的元凶 |
| 4 | **TRIM_UNUSED_KSYMS 白名单是小米构建机绝对路径** | 本地编译在 autoksyms 步骤直接失败 | 必须关闭该选项（导出全量符号，对模块是安全超集） |
| 5 | **SUSFS 补丁引用 6.3+ 的 VMA_PAD_START** | `fs/proc/task_mmu.c` 编译报 implicit declaration | 5.10 无 big-VMA padding，在 `susfs_def.h` 补 `#define VMA_PAD_START(vma) ((vma)->vm_end)` |
| 6 | **susfs4ksu 的 KSU 侧补丁与 KernelSU-Next v3.4.2 大量冲突** | 十几个 hunk FAILED | 改用 **BakaSU**（SUSFS 内置，无需 KSU 侧补丁），内核侧 50 补丁对 4ea09a298bb4 零冲突 |
| 7 | **BakaSU Kbuild 强制要求 git 仓库** | `Can't find BakaSU git submodule!` | 用官方 setup.sh（git clone）即可，别拷贝目录 |
| 8 | **boot v4 格式解析偏移** | 自写校验脚本误报"banner 不匹配" | v3/v4 内核数据固定在 4096 偏移，`header_size` 字段(1664)不可当偏移用；IKCFG 载荷是 gzip 不是 zlib |
| 9 | **vbmeta 其实是清白的** | 曾长期怀疑 AVB 拦截 | 对照实验（原厂内核原样重打包能开机）证明 modified LK 已绕过 boot 校验，禁 vbmeta 并非必需 |
| 10 | **本机 16GB 内存编不动 full LTO** | WSL 反复整机崩溃 | full LTO+CFI 链接峰值 >12GB；GitHub Actions 16GB runner 一次通过 |

## 构建要素（缺一不可）

| 要素 | 取值 | 依据 |
| --- | --- | --- |
| 内核源码 | AOSP `kernel/common` @ `4ea09a298bb470d0572d130b19cfa797583cd2b0`（android12-5.10） | 原厂 banner `5.10.209-android12-9-00019-g4ea09a298bb4-ab12292661` 反推 |
| config | `cfg_os205_stock.txt`（OS2.0.5 原厂 boot 的 IKCONFIG，6724 项） | 从原厂 Image 提取 |
| 工具链 | AOSP clang **r416183b**（12.0.5） | 原厂 `CONFIG_CC_VERSION_TEXT` 逐字符一致 |
| 版本串 | `.scmversion` = `-android12-9-00019-g4ea09a298bb4-ab12292661` | vendor 模块 vermagic 校验 |
| 编译参数 | `ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- LLVM=1 LLVM_IAS=1 CC=clang` | 见坑 #3 |
| root 方案 | BakaSU(main) + susfs4ksu `gki-android12-5.10` 内核侧补丁 | 见坑 #6 |
| 底包 | `boot/boot-hos205.img`（OS2.0.5 原厂 boot，magiskboot 原位替换） | 保留 ramdisk/header/vbmeta struct |

## 复现流程

1. 提取原厂内核版本与 config：
   ```powershell
   # banner: magiskboot unpack 原厂 boot.img 后 strings kernel | grep 'Linux version'
   python extract_ikconfig.py <原厂boot.img> cfg_os205_stock.txt
   ```
2. 修改 `.github/workflows/build-xaga-gki-bakasu-susfs.yml` 中的
   `KERNEL_COMMIT / SCMVERSION_SUFFIX / STOCK_BOOT / STOCK_CFG` 四组值
3. `git push origin main`（push 触发）或在 Actions 页 workflow_dispatch
   （可选 `enable_susfs`、`kernelsu_ref`）
4. 约 1~2 小时后从 run 页面下载 artifact `xaga-hos2-bakasu-susfs-boot`
5. 校验步骤会在日志里输出 `[PASS]` 与 sha256，失败不会上传 artifact

## 开机后验证 root

1. 安装 BakaSU/KernelSU 系管理器 APK（如 KernelSU Next、ReSukiSU 管理器）
2. 管理器应显示"工作正常"；`adb shell su -c id` 输出 `uid=0(root)`
3. SUSFS 隐藏：root 后装 susfs4ksu 模块，配置 `susfs` 路径/挂载屏蔽规则

## 关键文件

- `.github/workflows/build-xaga-gki-bakasu-susfs.yml` — 全部构建逻辑与校验
- `cfg_os205_stock.txt` — HyperOS 2 原厂内核 config
- `boot/boot-hos205.img` — OS2.0.5 原厂 boot（重打包底包）
- `boot/boot-stock.img` — 旧 MIUI 14 (A13) boot，仅存档，勿再使用
- `wsl_scripts/` — 本地调试脚本（版本对比、config 提取、重打包等）
