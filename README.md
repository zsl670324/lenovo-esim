# 联想eSIM

联想eSIM 1.2 —— 面向联想拯救者 Y70 等设备的可插拔 eUICC（eSIM 写卡）管理软件，液态玻璃界面。

> ⚠ 本软件只支持最新安卓17系统。

## 功能简介

- 读取可插拔 eUICC 卡片，查看已安装的 eSIM 配置
- 通过激活码或扫描二维码添加 eSIM 配置
- 启用 / 停用 / 删除 eSIM 配置
- 通过无线 ADB、USB ADB 或 Shizuku 连接授权
- 液态玻璃 UI：蓝紫渐变背景、玻璃卡片与按钮、全面屏适配、深色 / 浅色 / 跟随系统主题
- 检查更新：设置 → 隐私与关于 → 检查更新，对接本仓库 GitHub Releases，可在应用内下载并安装新版本

## 更新日志

- 1.2：BUG修复。
- 1.1：BUG修复。

## 下载与安装

- APK 请在本仓库 [Releases](https://github.com/zsl670324/lenovo-esim/releases) 下载 `lianxiang-esim.apk`。
- 当前版本：**1.2**（versionCode 57）。
- 本应用签名与原版不同，**覆盖安装原版会失败，请先卸载原版再安装**（卸载后应用数据不保留）；本修改版之间同签名，可直接覆盖升级。
- 首次通过应用内更新安装时，系统会要求允许本应用「安装未知应用」，按提示授权即可。

## 检查更新说明

应用内「检查更新」会请求 GitHub Releases 接口
`https://api.github.com/repos/zsl670324/lenovo-esim/releases/latest`，
比较最新 Release 标签与当前版本，显示最新版本与更新说明，并提供 APK 下载安装；
无新版本或网络失败时会在页面内提示。也可点「打开发布页面」在浏览器查看。

## 二次修改声明

本应用基于开源项目 [8bercue](https://github.com/sidnvy/8bercue) 二次修改：
仅修改界面（液态玻璃 UI、图标、名称、主题与更新入口等），未改动 eUICC 等核心功能代码。
界面与名称为修改版，仅供个人学习使用，与原作者及相关品牌无关。
本仓库遵循原项目开源协议（AGPL-3.0-only，见 `COPYING` 与 `LICENSING.md`），
修改后的源代码在本仓库公开。
