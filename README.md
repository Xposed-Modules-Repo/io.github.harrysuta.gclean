# 净果 Gclean

红果短剧中插广告拦截模块，基于 LSPosed（libxposed API 102）。

拦截项：切集插播、暂停位、片尾、角标、开屏、信息流广告；红包、金币挂件等界面推广元素。激励视频不拦截。

[源码仓库](https://github.com/HarrySuta/gclean) · [下载 APK](https://github.com/Xposed-Modules-Repo/io.github.harrysuta.gclean/releases/latest)

## 功能

| 分类 | 内容 |
|---|---|
| 广告拦截 | 切集插播 · 暂停位 · 片尾 · 角标 · 阅读器 · 听书 · 信息流 |
| 界面净化 | 红包金币挂件 · 继续看悬浮球 · 增长条 · 首页弹窗 · 我的页推广 |
| 会员权益 | VIP 标识 · 付费章节 · TTS · 离线（本地判定） |
| 导航与显示 | 底栏 tab 显隐 · 强制高刷 · 1080P |
| 系统与安全 | 禁下拉刷新 · 禁更新提示 · 禁评价弹窗 · 反环境检测 |

## 安装

要求 Android 10+、LSPosed 2.x / Vector。

1. 下载 APK 并安装
2. 在 LSPosed / Vector 中启用本模块
3. 强行停止红果短剧后重新打开

设置面板在宿主内：我的 → 设置 → 净果设置。

## 兼容性

| 项目 | 支持 |
|---|---|
| 系统 | Android 10+ |
| 框架 | LSPosed 2.x / Vector（libxposed API 102） |
| 目标应用 | 红果短剧 `com.phoenix.read` |
| 已实测 | 7.4.7.32 |

适配按类与方法的存在性判定，不锁版本号。版本超出适配范围时相关功能跳过，状态栏会显示原因。

## 限制

- 评价弹窗由服务端下发，按文案识别，不保证每次都能拦到
- 会员权益是本地判定，不改订单、票据与服务端校验
- 反检测只覆盖 Java 层

## 致谢

实现与实测数据借鉴自：SukiSU Nova（UI 基座）、mytomato、FanqieHook、readguo、ZEN、hongguo、clear-tomato、DOUX。

其中 SukiSU Nova、mytomato、readguo、hongguo、clear-tomato 为 GPL-3.0，署名与许可声明随本项目保留。

## 许可

MIT
