# xaga (Redmi Note 11T Pro) 内核直刷 boot.img — 最新 KSU CI 版

基于 ESK 内核源码（android12-5.10 / 5.10.255，匹配 MIUI 14 Android 13 `V14.0.7.0.TLOCNXM`），
注入**最新 KernelSU / SukiSU-Ultra CI 版**，直接重打包进你提供的原版 `boot.img`。

## 目录结构

```
xaga-boot-ksu/
├── .github/workflows/build.yml   # GitHub Actions 工作流
└── boot/
    └── boot-stock.img            # ← 原版 boot.img（你需要放进来，64MB）
```

## 分步操作

### 第 1 步：创建 GitHub 仓库并上传文件

1. 在 GitHub 新建一个**私有仓库**（如 `xaga-boot-ksu`）。
2. 把本目录推上去，并把原版 boot.img 放进 `boot/` 子目录：

```powershell
cd D:\wodewendang\Trae-CN\default\xaga-boot-ksu
mkdir boot
copy "E:\迅雷云盘\xaga_images_V14.0.7.0.TLOCNXM_13.0\images\boot.img" boot\boot-stock.img
git init
git add .
git commit -m "xaga boot kernel build with latest KSU"
git branch -M main
git remote add origin https://github.com/<你的用户名>/xaga-boot-ksu.git
git push -u origin main
```

> 64MB < 100MB 限制，可直接 push（会有 50MB 压缩警告，无碍）。

### 第 2 步：触发构建

1. 仓库页 → **Actions** → 选 **xaga-boot-latest-ksu** → **Run workflow**。
2. 选项：
   - `ksu_flavor`：`kernelsu`（官方最新 main）或 `sukisu`（SukiSU-Ultra，含 SUSFS/KPM 隐藏）
   - `ksu_ref`：`main` = 最新 CI 版；也可填固定 tag
   - `replace_dtb`：首次建议 `true`（ESK 成品同样替换）；万一异常重跑选 `false`
3. 跑完后在本次 run 页面 **Artifacts** 下载 `xaga-ksu-boot.img`。

### 第 3 步：刷入

```powershell
adb reboot bootloader
# 建议：禁验证（刷第三方 boot 的标准动作）
fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
fastboot flash boot xaga-ksu-boot.img
fastboot reboot
```

`vbmeta.img` 取自你的线刷包同名文件（原版即可，参数已在命令里）。

### 第 4 步：验证与回滚

- 安装管理器：注入 `kernelsu` → 用 [tiann/KernelSU](https://github.com/tiann/KernelSU/actions) 最新 manager APK；
  注入 `sukisu` → 用 [SukiSU-Ultra](https://github.com/SukiSU-Ultra/SukiSU-Ultra) 对应管理器。**两者必须同源**。
- 手机端验证：管理器显示"工作正常"，`su -c id` 输出 `uid=0(root)`。
- 卡开机回滚：

```powershell
adb reboot bootloader
fastboot flash boot boot\boot-stock.img
fastboot reboot
```

## 风险与说明

| 事项 | 说明 |
| --- | --- |
| 兼容性 | MIUI 14 (Android 13) 内核基线约 5.10.101，ESK 基线 5.10.255 同属 android12-5.10 KMI，向后兼容 |
| dtbo / vendor_boot | 不动。root 全部在 boot.img 内核侧实现 |
| GKI 1.0 | KernelSU 官方不支持直刷，本项目走"源码编译"路线，属于官方文档要求的方式 |
| 首次构建 | clang 版本或 config 冲突可能需 1-2 次调试，看 Actions 日志定位 |
| BL 已解锁 | 前提：Mi Unlock 已完成；刷 boot 不清数据，回滚也只动 boot 分区 |
