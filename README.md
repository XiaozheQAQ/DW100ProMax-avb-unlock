# DW100ProMax-AVB-Unlock

⚡ 为华强北 DW100Pro Max（指纹版）一键解锁 AVB 校验与 BootLoader 锁

---

## 项目简介

本工具用于 DW100Pro Max（SC9832E / SL8541E 平台）设备的：

- BootLoader 解锁
- AVB 校验关闭
- 深刷模式修复
- SPLLoader / UBoot / TrustOS 刷写恢复

仅提供 Release 版本，不提供源码。

---

## 支持设备

- DW100Pro Max（指纹版）
- 展讯 SC9832E / SL8541E 平台设备
- 已刷错 uboot / trustos / splloader 的救砖场景

---

## 功能说明

### [1] ADB 进入深刷并解锁

适用于系统正常可开机设备：

- adb reboot autodloader
- 自动进入下载模式
- 加载 FDL
- 写入 bootloader 相关分区
- 解除 AVB / BL 限制

---

### [2] Kick 进入 FDL2 并清理 SPLLoader

适用于无法进入深刷的设备：

- 强制 Kick 进入 FDL2
- 擦除 SPLLoader 分区
- 用于恢复 BROM / 救砖入口

⚠️ 注意：擦除后设备将无法正常启动

---

### [3] BROM 模式解锁 AVB

适用于 BROM 直连设备：

- 加载 FDL1 / FDL2
- 重写 bootloader 组件
- 解除 AVB 校验
- 恢复刷写能力

---

## 使用要求

- Windows 10 / 11
- ADB 已安装并可用
- Spreadtrum / SPD USB 驱动已安装
- 开启 USB 调试
- 设备电量 ≥ 50%

---

## Release 内容

请确保解压后包含以下文件：

- DW100ProMax-BootTool.bat
- SPRDClientCore.exe
- fdl1-noverify.bin
- fdl2-noverify.bin
- splloader.img
- uboot.img
- trustos.img

---

## 使用方法

1. 下载 Release 压缩包
2. 解压到英文路径（建议）
3. 右键管理员运行 `.bat`
4. 按菜单选择操作
5. 按提示连接设备

---

## 风险提示

⚠️ 本工具涉及 BootLoader 底层操作：

- 可能导致无法开机
- 可能清空系统引导链
- 错误镜像会直接变砖

建议提前备份：

- SPLLoader
- UBoot
- TrustOS
- Boot0 / Boot1

---

## 免责声明

本工具仅用于学习、研究与设备维护。

使用即表示用户已了解所有风险。

开发者不对任何损坏负责。

---

## 脚本下载

👉 [点击此处下载](https://github.com/XiaozheQAQ/DW100ProMax-avb-unlock/releases)

---
