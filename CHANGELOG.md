# 更新记录

## v1.5.9（versionCode 17）· 2026-12-22

- **应用内直接更新（自更新）**：打开智档或「设置 → 检查更新」时静默读取 `version.json`（`latestVersionCode`、`versionName`、`changelog`、`apkUrl`、`mirrors`、`size`、`sha256`、`fileName`）；有新版本弹「发现新版本 vX」+ 更新说明 +「立即更新」。点「立即更新」由原生在应用内下载 APK 到私有目录（通知栏进度、分块下载、超时与多镜像回退），校验 SHA-256 与字节数后通过自有 ContentProvider + `ACTION_VIEW(application/vnd.android.package-archive)` + `FLAG_GRANT_READ_URI_PERMISSION` 拉起系统安装；未开「安装未知应用」时给出说明与一键跳设置，返回后自动继续。失败给出可读原因与「重试」/「改用浏览器下载」；检查失败静默不打扰。覆盖安装，签名不变，本地数据保留。
- **提醒改由系统闹钟到点触发**：`AlarmManager.setExactAndAllowWhileIdle` + 本地通知，不打开 App 也会按时弹（无精确闹钟权限时回退 `setAndAllowWhileIdle`）；通知渠道 `zd_remind_v2`；`BOOT_COMPLETED` / 应用更新 / 改时间时区后自动重建全部提醒；点通知打开对应条目。
- **每条单独设提醒时间**：待办与经历都可单独设「日期 + 时分」，到点单独发一条通知（不再走默认时间）；可一键「清除，用默认」回到统一默认时间；列表和详情里显示每条自己的提醒时间；同一分钟多条都各自排程、各自发通知。
- **设置里新增 vivo 通知自查**：通知权限、精确闹钟、电池优化、自启动/后台高耗电状态与跳转按钮，「通知不弹怎么办」逐步路径说明（自启动、后台耗电管理选「允许后台高耗电」、关闭电池优化、允许通知）。
- **保留 1.5.8 全部改动**：精简启动提示（3 条要点 + 设置里 14 条功能介绍）、更新记录、回望月份行可点开 + 全部记录、简历按正文提炼 + 单条复制。
- **分发**：`version.json` 与 APK 同源托管在 GitHub 仓库，客户端多源竞速读取 `version.json`、APK 多镜像回退（`gh-proxy.com` / `ghproxy.net`）；固定链接 `zhidang-latest.apk` 永远指向最新版。
- **签名**：apksigner v1 + v2 + v3，证书 SHA-256 `c3163d45ffaf6985d91417e859fbc19b8793614b09ea2ef6907cede6a9d68a58`（与 1.5.7 / 1.5.8 同一张 debug 证书）；包名 `com.zhidang.app`，minSdk 24，targetSdk 36。新增权限 `SCHEDULE_EXACT_ALARM`、`USE_EXACT_ALARM`、`REQUEST_INSTALL_PACKAGES`、`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` 与只读 `ApkProvider`（`com.zhidang.app.apkprovider`，exported=false，grantUriPermissions=true）。
- **安装包**：`zhidang-1.5.9-vc17.apk`（210,939 字节）
  SHA-256：`72b291e4bc901d620f2cf5c1297ae3676e513c07014aa83b04db59e2fb4d4001`

## v1.5.8（versionCode 16）· 2026-12-22

- **启动提示精简**：首次启动不再弹 14 条全文，改为 3 条要点 +「知道了」，并提示「详细功能在 → 设置 → 功能介绍」；完整 14 条只在主动点开时展示。覆盖升级首次启动显示本版「这次更新了什么」。
- **自动更新提示**：启动后静默读取同域/配置域名的 `version.json`（`latestVersionCode`、`versionName`、`changelog`、`downloadUrl`），`versionCode` 更大时弹一次「发现新版本」，带「去下载」「以后再说」「不再提示此版本」；请求失败静默忽略。只在检查更新时联网，不下载、不上传用户数据。
- **更新记录**：设置新增「更新记录」（按版本倒序，列每版要点）与「检查更新」。
- **回望页可点**：月份行可点击展开/收起该月记录列表，每条可点开详情（正文、时间、标签）；统计行附近新增「看这一年的全部记录」入口。
- **简历模块**：每条经历可点开看完整内容；每句新增单独复制（保留「复制全部」）；句子改为按经历正文提炼（做了什么、方法、结果），正文为空才退回用标题，不编造正文外事实。
- **下载**：固定直链 `zhidang-latest.apk` 永远指向最新版；下载页显示版本、大小、SHA-256 与安装步骤。
- **签名**：apksigner v2 + v3，证书 SHA-256 `c3163d45ffaf6985d91417e859fbc19b8793614b09ea2ef6907cede6a9d68a58`（与 1.5.7 同一张 debug 证书，可覆盖安装）；包名 `com.zhidang.app`，minSdk 24，targetSdk 36。
- **安装包**：`zhidang-1.5.8-vc16.apk`（194,555 字节）
  SHA-256：`9f071aba37f4ffeb904ab6cc2785a7cf1b2c4e496b814c44cb64b6fb7b5f059a`

## v1.5.7（versionCode 15）· 2026-12-21

- 修复安装包签名：改用 apksigner 标准流程（v2 + v3），证书与前版一致，可直接覆盖升级。
- 界面同 1.5.6：经历正文可直接编辑；待办条目显示摘要。

## v1.5.4（versionCode 12）· 2026-12-21

- 新增「功能介绍」页面（14 条），设置内入口；首次启动与覆盖升级后首次启动各自动展示一次。
