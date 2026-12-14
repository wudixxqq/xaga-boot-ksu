# SukiSU-Nova 与 FinaSU 集成说明

适用设备/系统：Redmi Note 11T Pro (xaga / MT6895)，**HyperOS 2.0.5.0 ULOCNXM (Android 14)**。
本文档基于已实测成功的 BakaSU 工作流（README.md），记录另外两套 root 方案的集成方式、配置要点、注意事项与验证方法。

## 1. 集成对象与版本选择

| 方案 | 仓库 | 集成分支 | 选择依据 |
| --- | --- | --- | --- |
| BakaSU（基准，已验证） | `Baka-SU/BakaSU` | `main` | KernelSU-Next 系，SUSFS 内置 |
| **SukiSU-Nova** | `SukiSU-Nova/SukiSU-Nova` | **`builtin`** | main 分支 Kconfig 无 SUSFS 符号（面向 LKM）；`builtin` 分支含完整 `CONFIG_KSU` + 28 项 SUSFS 符号，专为 GKI 内置集成维护 |
| **FinaSU** | `LyraVoid/FinaSU` | **`dev`** | 官方 `kernel/setup.sh` 默认 ref 即 dev；Kconfig 明确适配 SUSFS **v2.4.0** 内核补丁（含 `KSU_SUSFS_PRIORITY_UID_FILTER`），与本项目补丁集精确匹配 |

三者共享同一套不可动摇的基线（缺一即循环重启，教训见 README）：

- 内核源码：`kernel_common @ 4ea09a298bb470d0572d130b19cfa797583cd2b0`（原厂 5.10.209-ab12292661）
- config：`cfg_os205_stock.txt`（原厂 boot 的 IKCONFIG 全量 6724 项）
- 工具链：AOSP clang **r416183b**（12.0.5）
- `.scmversion = -android12-9-00019-g4ea09a298bb4-ab12292661`（vermagic）
- 底包：`boot/boot-hos205.img`，magiskboot 原位替换

## 2. 工作流清单

| 文件 | 触发 | 产物 artifact |
| --- | --- | --- |
| `.github/workflows/build-xaga-gki-bakasu-susfs.yml` | push / 手动 | `xaga-hos2-bakasu-susfs-boot` |
| `.github/workflows/build-xaga-sukisu-nova-susfs.yml` | push / 手动（`novasu_ref`、`enable_susfs`） | `xaga-hos2-sukisu-nova-susfs-boot` |
| `.github/workflows/build-xaga-finasu-susfs.yml` | push / 手动（`finasu_ref`、`enable_susfs`） | `xaga-hos2-finasu-susfs-boot` |

统一执行步骤（12 步）：检出 → 依赖 → swap → 内核源码 → clang → **KSU 注入** → SUSFS 补丁 → 配置 → 编译 → 重打包 → **校验** → 上传。

统一结果校验逻辑（任一失败则不上传产物）：

1. boot 头四项（header_version/header_size/ramdisk_size/os_version）与原厂一致、镜像等长
2. 内核 banner == `Linux version 5.10.209-android12-9-00019-g4ea09a298bb4-ab12292661`
3. IKCONFIG 内嵌 config 断言：`KSU=y`、`LTO_CLANG_FULL=y`、`CFI_CLANG=y`、`SHADOW_CALL_STACK=y`、`KASAN_HW_TAGS=y`、`MODVERSIONS=y`、`ASM_MODVERSIONS=y`、`MODULE_SCMVERSION=y`、（启用时）`KSU_SUSFS=y`
4. Image 内存在 `kernelsu`/`KernelSU` 与 `susfs_` 符号串

## 3. 两套集成的关键差异（配置要点）

### SukiSU-Nova

- **不能用它的 setup.sh**：脚本克隆源指向私有镜像 `git.zako.shirkneko.top`，CI 不可达。工作流改为从 GitHub 官方仓库 `git clone -b builtin` 后手工执行等效三步：
  1. `ln -sfn ../KernelSU/kernel drivers/kernelsu`
  2. `drivers/Makefile` 追加 `obj-$(CONFIG_KSU) += kernelsu/`
  3. `drivers/Kconfig` 的 `endmenu` 前插入 `source "drivers/kernelsu/Kconfig"`
- `CONFIG_KSU` 是 **tristate**，内置必须 `-e KSU`（=y），不能 =m
- 依赖 `KPROBES && EXT4_FS`（原厂 config 均已满足）
- SUSFS 子选项默认 y，显式打开主开关 `KSU_SUSFS` 即可
- KPM 选项保持默认 n（与原厂 KMI 无冲突的最小配置）

### FinaSU

- 直接用官方 setup.sh：`FINASU_REF=dev sh kernel/setup.sh`，它自己完成 clone（GitHub 源）+ symlink + Makefile/Kconfig 钩子，且以 git 仓库形式存在（满足 Kbuild 的 git 检查）
- 钩子后端 choice 保持默认 **`KSU_HOOK_TRACEPOINT`**（依赖 `HAVE_SYSCALL_TRACEPOINTS`，arm64 满足）。`KSU_HOOK_SUSFS_INLINE` 需要其 pin 的特定 SUSFS 补丁版本，勿轻易切换
- `KSU_SUSFS` 额外依赖 `THREAD_INFO_IN_TASK`（原厂 =y，满足）
- 比 BakaSU 多一个 `KSU_SUSFS_PRIORITY_UID_FILTER`（SUSFS v2.4.0 起内核补丁无条件引用其 helper，工作流显式开启）

### 通用注意事项

- **`CROSS_COMPILE=aarch64-linux-gnu-` 必须出现在 olddefconfig 与 make 全程**，否则 LTO/CFI/SCS/KASAN_HW_TAGS 被静默关闭 → 必循环重启（本项目最大教训）
- **`TRIM_UNUSED_KSYMS` 必须关闭**（白名单是小米构建机绝对路径）
- **VMA_PAD_START 兼容宏**：susfs4ksu 补丁按 6.3+ 大 VMA 布局编写，5.10 需在 `include/linux/susfs_def.h` 追加 `#define VMA_PAD_START(vma) ((vma)->vm_end)`
- boot v4 解析：内核数据在 **4096** 偏移（`header_size` 字段不可用），IKCFG 载荷为 **gzip**
- 三套方案**互斥**，一台手机同一时间只能刷其中一个的 boot.img；管理器 APK 必须与内核同源

## 4. 全流程测试方法

1. **CI 即测试**：每次 push 对应 workflow 文件自动触发；或 Actions 页 workflow_dispatch 指定 ref
2. 观察 run 是否 12 步全绿；校验步骤日志输出 `[PASS] 校验通过 sha256=...`（sha256 记入发布说明）
3. 下载 artifact 后本地可复验（仓库内脚本）：
   ```powershell
   wsl -u root python3 wsl_scripts/test_parse_fix.py <下载的boot.img>
   # 期望: banner5.10.209: True, ikconfig 正常, CONFIG_KSU=y
   ```
4. 真机验证（用户手动重启，符合操作约定）：
   ```powershell
   fastboot flash boot <对应方案的boot.img>
   # 开机后：
   adb shell uname -r          # 期望 5.10.209-android12-9-00019-g4ea09a298bb4-ab12292661
   adb shell su -c id          # 期望 uid=0(root)
   ```
5. SUSFS 验证：root 后安装 susfs4ksu 模块 / 用管理器 SUSFS 页添加 `add_sus_path`、`spoof_uname`，在检测 App 中确认隐藏生效
6. 回滚：`fastboot flash boot "E:\迅雷云盘\xaga_images_OS2.0.5.0.ULOCNXM_14.0\images\boot.img"`

## 5. 管理器 APK 对应关系

| 内核方案 | 管理器 |
| --- | --- |
| BakaSU | BakaSU 管理器 / ReSukiSU 系 |
| SukiSU-Nova | SukiSU Nova 管理器（仓库 manager/ 或 releases） |
| FinaSU | FinaSU 自带 Material 3 管理器（仓库 releases） |
