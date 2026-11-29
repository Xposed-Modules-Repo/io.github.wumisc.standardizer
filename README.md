# 标准化软件边界（Standardizer）

**让每个 App 只干本职工作**：购物软件只做购物，下载软件只做下载，不可以变成短视频软件。

软件厂商不改变，我们改变软件厂商。

- 包名：`io.github.wumisc.standardizer`
- 框架：LSPosed（libxposed API 102 + 旧版 API 82 双入口）+ KernelSU 4.2.0+ 双引擎
- 源码：独立仓库维护，本仓库为模块发布仓库（Release 附带 APK）

基于 **LSPosed + KernelSU 双引擎** 的高权限应用功能边界约束工具。选择目标应用进行「标准化构造 Hook」，隐藏其越界功能入口（短视频流、直播 Tab、种草信息流等），保留核心功能不受影响。

## 标准化策略

当前强度为 **隐藏入口**（最温和方案）：

- 只隐藏越界功能的入口控件，不拦截 Activity 跳转、不修改网络请求；
- 文本匹配仅作用于屏幕底部 30% 的标签区，且要求短文本（≤8 字）精确匹配，避免误伤商品标题、搜索结果等正常内容；
- 命中文本后向上收敛到标签项容器再整体隐藏，保证入口整块消失；
- 资源 id 名称匹配全页面生效，用于无文本入口；
- 布局变化后 500ms 节流重扫，对抗动态恢复的入口；
- 全部 Hook 逻辑 runCatching 兜底 + 框架 PROTECTIVE 异常保护，最大限度降低目标应用崩溃与风控风险。

## 双引擎架构

```
管理器 App（Compose Miuix）
 ├─ 规则仓库 filesDir/rules.json（唯一事实来源）
 ├─ SharedPreferences("standardizer") ──→ libxposed 远程偏好（免 root 通道）
 └─ KSU 特权引擎（su）
     ├─ 部署规则 → /data/adb/standardizer/（持久化）
     │            → /data/local/tmp/standardizer/（目标进程可读）
     ├─ ksud module install 安装 KSU 守护（开机自动同步规则）
     └─ logcat 读取 Hook 日志

目标应用进程（LSPosed 注入）
 ├─ ModernEntry：libxposed API 102（主入口，支持 replaceHook 原生热重载）
 ├─ LegacyEntry：Xposed API 82（旧框架兼容入口）
 └─ HookCore：仅 Hook Application.attach 一个方法，
     其余走标准 ActivityLifecycleCallbacks + View 遍历
```

Hook 侧规则读取顺序：远程偏好 → KSU 公共规则文件 → 模块 APK 内置默认规则。三条通道互为兜底，无 root 时现代 API 也能正常拿到管理器配置的规则。

## 内置标准化目标（默认作用域）

| 应用 | 类别 | 默认隐藏入口 |
| --- | --- | --- |
| 淘宝 | 购物 | 逛逛 / 视频 / 直播 / 短视频 |
| 京东 | 购物 | 逛 / 视频 / 直播 / 短视频 |
| 拼多多 | 购物 | 多多视频 / 视频 / 直播 |
| 迅雷 | 下载/工具 | 短视频 / 看点 / 直播 / 发现 |
| 夸克 | 下载/工具 | 短剧 / 视频 / 看点 / 小说 |
| 系统/HeyTap 浏览器 | 下载/工具 | 短剧 / 视频 / 看点 / 小说 |

支持在管理器中添加任意自定义应用并配置隐藏关键词与资源 id 名称（自定义应用需手动加入 LSPosed 作用域）。

## 使用步骤

1. 安装 APK，在 LSPosed 中启用「标准化软件边界」模块，作用域勾选目标应用（默认作用域已内置）；
2. （可选，推荐）管理器「设置」页授权 root 后点击「安装 KSU 守护组件」，重启后规则开机自动同步；
3. 「应用」页开关目标应用的标准化，点击卡片进入详情配置隐藏关键词 / 资源 id；
4. 保存即生效：root 环境自动部署规则；目标应用下次进入页面时应用新规则（无需重启目标应用）；
5. 「日志」页可查看 Hook 侧实际隐藏记录（tag：`StdHook`）。

## 环境要求

- Android 10+（minSdk 29）
- LSPosed（支持 libxposed API 102 的版本获得完整体验，含热重载与免 root 规则通道）
- KernelSU 4.2.0+（可选，用于规则持久化部署、开机守护与日志读取）

## 已知边界

- 纯 Compose 渲染的页面没有 TextView / 资源 id，视图遍历方案无法命中，需目标页面为传统 View 体系（当前内置目标的主页底部 Tab 均为 View 体系）；
- 隐藏入口不阻止深链 / 推送直接拉起越界页面（这是「隐藏入口」强度的既定边界，如需拦截跳转可升级为「入口+跳转双拦截」）；
- 目标应用大版本更新可能改动 Tab 文案，关键词可在管理器中自行增删。