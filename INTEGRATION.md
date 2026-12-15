# SukiSU-Nova 集成说明（FinaSU 已放弃）

适用设备/系统：Redmi Note 11T Pro (xaga / MT6895)，**HyperOS 2.0.5.0 ULOCNXM (Android 14)**。
本文档基于已实测成功的 BakaSU 工作流（README.md），记录 SukiSU-Nova 方案的集成方式、配置要点、注意事项与验证方法；FinaSU 方案的放弃结论与原因链见第 6 节。

## 1. 集成对象与版本选择

| 方案 | 仓库 | 集成分支 | 选择依据 |
| --- | --- | --- | --- |
| BakaSU（基准，已验证） | `Baka-SU/BakaSU` | `main` | KernelSU-Next 系，SUSFS 内置 |
| **SukiSU-Nova** | Gitea 主仓 `shirkneko/SukiSU`（GitHub `SukiSU-Nova/SukiSU-Nova` 为滞后镜像） | `builtin` / `main` | `builtin` 含完整 `CONFIG_KSU` + SUSFS 符号（已真机验证）；`main` 为最新 CI 线，KPM 走新 UAPI，须配 main 线管理器 |
| ~~FinaSU~~ | `LyraVoid/FinaSU` | — | **已放弃**，原因链见第 6 节 |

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
| `.github/workflows/build-xaga-sukisu-nova-kpm-susfs.yml` | push / 手动（`novasu_ref` 默认 main） | `xaga-hos2-sukisu-nova-kpm-susfs-boot` |

统一执行步骤（12 步）：检出 → 依赖 → swap → 内核源码 → clang → **KSU 注入** → SUSFS 补丁 → 配置 → 编译 → 重打包 → **校验** → 上传。

统一结果校验逻辑（任一失败则不上传产物）：

1. boot 头四项（header_version/header_size/ramdisk_size/os_version）与原厂一致、镜像等长
2. 内核 banner == `Linux version 5.10.209-android12-9-00019-g4ea09a298bb4-ab12292661`
3. IKCONFIG 内嵌 config 断言：`KSU=y`、`LTO_CLANG_FULL=y`、`CFI_CLANG=y`、`SHADOW_CALL_STACK=y`、`KASAN_HW_TAGS=y`、`MODVERSIONS=y`、`ASM_MODVERSIONS=y`、`MODULE_SCMVERSION=y`、（启用时）`KSU_SUSFS=y`
4. Image 内存在 `kernelsu`/`KernelSU` 与 `susfs_` 符号串

## 3. 集成关键差异（配置要点）

### SukiSU-Nova

- **源仓库是 Gitea 主仓** `https://git.zako.shirkneko.top:20004/shirkneko/SukiSU.git`（GitHub `SukiSU-Nova/SukiSU-Nova` 是滞后约 1 个月的镜像，勿作 CI 源）。工作流从 Gitea clone 后手工执行等效三步：
  1. `ln -sfn ../KernelSU/kernel drivers/kernelsu`
  2. `drivers/Makefile` 追加 `obj-$(CONFIG_KSU) += kernelsu/`
  3. `drivers/Kconfig` 的 `endmenu` 前插入 `source "drivers/kernelsu/Kconfig"`
- `CONFIG_KSU` 是 **tristate**，内置必须 `-e KSU`（=y），不能 =m
- 依赖 `KPROBES && EXT4_FS`（原厂 config 均已满足）
- SUSFS 子选项默认 y，显式打开主开关 `KSU_SUSFS` 即可
- **Gitea clone 偶发网络抖动**：KPM 工作流已加健壮化——`--filter=blob:none` 部分克隆（commit 历史完整，不影响版本公式）×4 重试 → 全量 clone 兜底 → `rev-list count > 1000` 断言

### SukiSU-Nova KPM（开启内核补丁模块加载）

- 配置：`scripts/config -e KPM`（`select KALLSYMS`+`KALLSYMS_ALL`，`depends on KSU && 64BIT`）。官方文档确认 Nova 的 KPM 为**原生移植自 APatch**，**不需要** `SukiSU_KernelPatch_patch` 外挂补丁集（那是 SukiSU Ultra 路线）
- **管理器↔内核必须同分支**：main 线 KPM 走新 UAPI `KSU_IOCTL_EXTENSION`（`KSU_EXTENSION_KPM`）；管理器的判定是跑 `ksud kpm list`，内核回 `Failed to get kpm list:` 即显示"不支持KPM"。刷 builtin 内核配 main 线管理器（或反之）会因传输机制不匹配而"不支持"
- Kconfig 标注 KPM "可能影响系统稳定性"，默认 n，此处显式开启

### 通用注意事项

- **`CROSS_COMPILE=aarch64-linux-gnu-` 必须出现在 olddefconfig 与 make 全程**，否则 LTO/CFI/SCS/KASAN_HW_TAGS 被静默关闭 → 必循环重启（本项目最大教训）
- **`TRIM_UNUSED_KSYMS` 必须关闭**（白名单是小米构建机绝对路径）
- **VMA_PAD_START 兼容宏**：susfs4ksu 补丁按 6.3+ 大 VMA 布局编写，5.10 需在 `include/linux/susfs_def.h` 追加 `#define VMA_PAD_START(vma) ((vma)->vm_end)`
- boot v4 解析：内核数据在 **4096** 偏移（`header_size` 字段不可用），IKCFG 载荷为 **gzip**
- 各方案**互斥**，一台手机同一时间只能刷其中一个的 boot.img；管理器 APK 必须与内核同源、**同分支**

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
| SukiSU-Nova | SukiSU Nova 管理器（Gitea Actions CI 产物；KPM 功能需 main 线内核 + main 线管理器配套） |

## 6. FinaSU 放弃记录（2026-12-15）

**结论：放弃 FinaSU 方案，相关代码/工作流/产物已全部删除。** 本文档不再保留其集成步骤。

### 现象
CI 构建全部成功、校验全绿、真机可正常开机，但 FinaSU 管理器始终显示 **"未安装"**（root 实际存在，`adb shell su` 可用，握手失败）。

### 排查与修复链（三轮，逐层修复后仍失败）
1. **UAPI 版本不匹配**：官方 v2.0.4 APK 内置 ksud 为 UAPI 6，而 FinaSU dev 分支已 bump 到 UAPI 7（上游自身脱节）→ 将内核 pin 到 commit `562c77199`（UAPI 6）。修复后仍"未安装"。
2. **管理器签名未内置**：FinaSU 内置模式要求编译期注入 `KSU_EXPECTED_SIZE`/`KSU_EXPECTED_HASH`（管理器 APK v2 签名块首证书 DER 的 size+sha256）→ 解析 APK 提取（size=`0x0108`，hash=`5cc2dc9d...868ab`）并传入 make。修复后仍"未安装"。
3. **钩子后端不匹配**：源码分析表明 App 沙箱内 ksud 的唯一正道是内核 execve 时注入驱动 fd，而该注入（preinit）依赖 **SUSFS Inline 后端**（`CONFIG_KSU_HOOK_SUSFS_INLINE=y`）的直接调用点；默认 Tracepoint 后端下 ksud 走 install syscall 必被 seccomp 拦截 → Run #4 切 Inline 后端并验证补丁含全部 12 个调用点。构建成功（Run #4），真机刷入后**仍然"未安装"**。

### 放弃原因
- 三层已知配对机制全部修正后依旧无法完成管理器握手，剩余差异指向 FinaSU 官方构建环境（preinit 镜像注入路径、其 CI 固定工具链/补丁组合）与第三方 GKI 重打包流程之间的隐性依赖，继续排查成本不可控。
- 同基线下 SukiSU-Nova（含 SUSFS、KPM 变体）已真机验证可用，功能完全覆盖 FinaSU 的诉求，无保留双方案的必要。
