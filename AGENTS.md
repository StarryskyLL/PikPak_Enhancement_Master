# AGENTS.md

本仓库是 [digbug82/PikPak_Enhancement_Master](https://github.com/digbug82/PikPak_Enhancement_Master) 的个人 fork。
维护原则只有三条：**以上游更新为主线 → 只追加自己需要的小功能 → 合并上游时同步 README 并重新登记个人增强**。

- origin：`https://github.com/StarryskyLL/PikPak_Enhancement_Master.git`（自己的仓库）
- upstream：`https://github.com/digbug82/PikPak_Enhancement_Master.git`（上游，已配置）
- 主分支：`main`，跟踪 `origin/main`

---

## 1. 个人增强功能清单

新增/修改个人功能后，**必须同时更新本节和 README「更新日志 > 个人增强说明」**，两处内容保持对应。

| # | 功能 | 类型 | 实现位置 | 说明 |
| --- | --- | --- | --- | --- |
| 1 | 清理图片文件 | 新增 | `UI.btnCleanImages.onclick`（约 81995 行）；工具栏 `#pk-clean-images` | 从当前目录递归扫描所有子目录，按图片扩展名与文件类型识别图片，统计数量与总大小，确认后批量删除；遵循资源管理器保护名单，查重/透视/分享解析等虚拟视图下禁用 |
| 2 | 重命名拆分名称与后缀 | 优化 | `splitPkFileName()` / `showPrompt()` 的 `renameKind` 分支（约 21152 行） | 文件名框与后缀框上下分排，后缀框（含固定不可编辑的 `.` 分隔符）动态位于文件名框右下角；打开对话框时文件重命名默认选中主名，文件夹重命名默认全选并移除右下角「全选」按钮；重名与长度按拼接后的完整文件名校验；批量重命名保持上游逻辑 |
| 3 | 文件夹右键菜单移除「清理空文件夹」 | 调整 | `UI.ctx` 构建处（约 16189 行） | 只删右键菜单项；工具栏 `#pk-prune` 按钮与 `Ctrl + Delete` 快捷键保留 |
| 4 | 更新检测与安装源分离 | 调整 | `.user.js` / `.meta.js` 头部 `@updateURL`、`@downloadURL`；README 各语言安装按钮；`I18N_CONF` 与 `i18n/manifest.json` | 自动更新（含 README 安装链接）全部指向本仓库 raw 地址，更新时安装本仓库产物；内置检查 `CONF.scriptUpdateManifestUrl` 仍读上游 `version.json`，仅用于提示「上游已发版、待合并」；i18n 清单与语言包地址指向本仓库 raw，保证个人功能文案的翻译生效 |
| 5 | 作者署名补充 | 调整 | `.user.js` / `.meta.js` 头部 `@author` | 在 `digbug82` 之后追加 `StarryskyLL`，保留上游作者署名，不动 `@namespace` |
| 6 | 剩余存储空间显示 | 新增 | `refreshQuotaText()` / `updateQuotaUI()`（约 83883 行）；`#pk-quota-remaining` | 左下角存储空间面板显示「剩余 x」容量，悬停提示同步补充剩余空间；随现有配额刷新逻辑更新，最大化与隐藏按钮文字模式下自适应字号 |
| 7 | 云下载剩余次数显示 | 新增 | `getCloudDownloadQuotaDisplay()` / `paintCloudDownloadQuotaText()` / `updateQuotaUI()`（约 83915 行）；`#pk_cloud_quota_text` | 读取 `/drive/v1/about` 的 `quotas.cloud_download`，在「创建云下载任务」弹窗显示今日云下载剩余 `{n} / {t}` 次（已用 `{u}` 次）；会员显示不限次数，每日 00:00（UTC+8）重置；随现有配额刷新逻辑更新 |
| 8 | 磁链全选时优先秒传保存 | 优化 | `executeMagnetPreviewResult()`（约 11181 行） | 修复「全选即云下载」导致单文件磁链无法走秒传的问题：全部选中文件都有 gcid 时改走 `executeMagnetInstantSelection()` 秒传保存；有未收录文件时仍提交云下载，秒传全部失败时回退云下载 |
| 9 | 磁链保存方式提示 | 新增 | `updateMagnetSelectionState()` / `#pk_magnet_route_hint`（约 73960 行） | 磁链预览弹窗按当前选择实时提示「保存方式：秒传（不消耗云下载次数）」或「保存方式：云下载（消耗 1 次云下载次数）」；所选文件均未收录时提示无法秒传；提示条固定预留高度，只切换可见性，不随选择状态引起布局跳动 |
| 10 | 极速模式账号信息显示 | 新增 | `paintAccountProfile()` / `loadAccountProfile()`（约 83980 行）；`#pk-account-chip` | 在顶栏切换主题按钮左侧显示当前登录账号的名字与账号，两行右对齐，支持拖选复制；读取 `user.mypikpak.com/v1/user/me` 的 `name` 与 `email` / `phone_number`，失败时回退 `/drive/v1/about` 的 `sub` |
| 11 | 左下角每日限额显示 | 新增 | `paintDailyQuotaText()`（约 84050 行）；`#pk-daily-quota-text`、`#pk-daily-quota-bar` | 左下角存储空间面板下方显示每日限额与当日剩余流量（读 `/vip/v1/quantity/list?type=transfer` 的 `download_daily`，仅非会员且 `total_assets > 0` 时显示）及按已用比例的进度条；悬停显示已用 / 总量与重置时间；随 `updateQuotaUI()` 强制刷新 |
| 12 | 多账号额度记录 | 新增 | `recordAccountQuotaSnapshot()` / `openAccountQuotaLedger()`（约 84050 行）；`#pk-set-menu-account-quota`、`#pk-account-chip` | 本地记录各账号每日下载额度：现有额度刷新取得 `download_daily` 时自动写入，退出 PikPak 前再保存最后一份；设置菜单「账号额度记录」或点顶栏账号区域打开，逐账号显示昵称、账号、今日剩余、已用 / 总量与进度条；账号标识优先取 `about.sub`，缺失时回退本地 `credentials` 的 `sub` 与 `/v1/user/me` 的 `sub`，切换账号自动刷新账号资料；仅本机存储（`pk_account_quota_records`，strict-local），不存凭据、不新增请求、不轮询；跨日记录标「已过每日重置」并按新一日重置进度条与已用显示，不沿用前一天进度 |

与以上功能配套的 i18n 键：`btn_clean_images`、`tip_clean_images`、`msg_clean_images_confirm`、`msg_clean_images_none`、`msg_clean_images_found`、`msg_clean_images_done`。剩余存储空间显示复用现有 `storage_remaining` 键。云下载剩余次数显示新增 `cloud_download_quota_remaining`、`cloud_download_quota_unlimited`、`cloud_download_quota_loading`、`cloud_download_quota_unavailable`、`tip_cloud_download_quota_reset`。磁链保存方式提示新增 `msg_magnet_route_instant`、`msg_magnet_route_cloud`、`msg_magnet_route_no_ready`。账号信息显示新增 `label_account_info`、`account_info_loading`、`account_info_unavailable`。每日限额显示新增 `lbl_daily_quota`。账号额度记录新增 `btn_account_quota_ledger`、`tip_account_quota_ledger`、`title_account_quota_ledger`、`desc_account_quota_ledger`、`account_quota_ledger_*`、`lbl_account_quota_*` 等 25 个键。

## 2. 合并上游更新（核心流程）

```powershell
git fetch upstream
git log --oneline HEAD..upstream/main      # 先看上游新增了什么
git merge upstream/main                     # 或 git rebase upstream/main
```

冲突处理原则：

1. 冲突时**以上游实现为准**，再把自己的小功能按上游新代码结构重做，不要为了省事保留旧实现。
2. 上游删除/重构了个人功能依赖的函数（如 `coreRecursiveEngine`、`showPrompt`、`showDeleteConfirm`），必须适配新接口，不能回退上游改动。
3. 合并完成后跑一遍第 4 节的校验清单。

### 2.1 README.md 同步（硬性要求）

合并上游后，README.md 按以下顺序处理：

1. **先整份以上游 README.md 为基准更新**：上游新增或改写的章节、功能说明、FAQ、安装指南、更新日志条目一律完整保留，不得删减，也不要改写上游文案。
2. 然后在「更新日志」顶部重新加入 `### 个人增强说明` 一节：说明本仓库是个人增强 fork、以合并上游为主、版本号前三段跟随上游、第四段为本地序号。
3. 把个人功能按上游更新日志的格式（`* 新增**功能名**，说明`）写进 `#### 基于上游 Vx.y.z` 小标题下；上游发新版本时新增对应小标题，旧小标题保留。
4. 在「致谢」末尾保留 `### 个人增强说明` 段落，交代 fork 来源、个人功能基于上游代码、版权归属上游作者与贡献者。
5. 合并后核对：README 中不应出现只有上游才有、却被个人改动覆盖掉的内容。

### 2.2 版本号

- **版本号格式**：`<上游 x.y.z>.<本地序号>`，例如 `5.4.1.1`。前三段必须与上游 `@version` 一致，第四段是本仓库的个人版本序号。
- **本地序号**：每次改动脚本并要交付时（个人功能、修复、i18n 文案等）把第四段 `+1`，并同步修改 `PikPak_Enhancement_Master.user.js` 与 `PikPak_Enhancement_Master.meta.js` 的 `@version`；纯文档提交不动。合并上游新版本后，前三段换成上游版本号，第四段从 `1` 重新开始；`.meta.js` 头部与 `.user.js` 头部保持一致。
- **不要用** `5.4.1-1`、`5.4.1+1` 这类 Pre-release / build metadata 写法（版本比较里分别会低于 `5.4.1` 或被忽略）；只用四段纯数字。脚本内置 `compareScriptVersion()` 已支持多段比较：`5.4.1.1 > 5.4.1` 不会误报，上游 `5.4.2 > 5.4.1.1` 仍会提示待合并。
- **version.json**：保持上游原样不动，只作上游基线。内置检查 `CONF.scriptUpdateManifestUrl` 读的是**上游** `version.json`，作用仅是「上游已发版、提醒我合并」。
- **更新源**：`.user.js` / `.meta.js` 头部的 `@updateURL`、`@downloadURL` 指向本仓库 raw 地址，README 各语言「立即安装」链接同样指向本仓库；自动更新只安装本仓库产物，永远不会被上游地址覆盖。
- 因为第四段会随个人功能更新递增，推送到本仓库后，指向本仓库 `@updateURL` / `@downloadURL` 的脚本管理器会正常判定有新版本并拉取本仓库产物；合并上游后前三段变化同样会触发更新提示。

### 2.3 i18n

- 简体中文文案内置在 `.user.js`，其余 6 个语言文件在 `i18n/`（`en`、`ko`、`ja`、`id`、`ms`、`tc`）。
- 新增或修改任何用户可见文案，必须 **6 个语言文件同步改**，不能只改中文或英文。
- 每次改动 i18n 文件后，把 `i18n/manifest.json` 的 `version` 后缀递增（如 `5.4.0-i18n-002` → `5.4.0-i18n-003`），否则客户端不会重新拉取语言包。
- 文案统一通过 `getStrings()` / `LC.xxx` 读取，禁止在界面代码里硬编码中文。

## 3. 个人功能的实现约定

- **单文件构建**：全部逻辑都在 `PikPak_Enhancement_Master.user.js`（约 8.6 万行），不拆分构建流程、不引入打包工具。
- **就近插入**：新功能贴着同类既有代码写，复用上游工具函数（`showConfirm`、`showDeleteConfirm`、`coreRecursiveEngine`、`getStrings`、`fmtSize`、`formatI18nCount`、`captureManagerViewContext` 等），不要重复造轮子。
- **命名沿用上游风格**：`btnXxx` / `msg_xxx` / `UI.btnXxx` / `showXxx`，个人新增的 DOM id 加 `pk-` 前缀。
- **桌面与移动端一致**：新增按钮或菜单项要同时处理桌面工具栏、移动端底部操作栏与 `dispatchMobileContextButton` 清单，并在各模式的显隐列表里补齐（上游用小数组统一控制 `style.display`）。
- **批量删除类功能必须遵守保护约定**：读取 `gmGet('pk_skip_bl_on_del', true)` 与 `S.blSet`，命中资源管理器名单的项跳过。
- **不改变上游既有行为的默认值**：若确需改动，必须在个人增强说明中写明。

## 4. 提交前校验

```powershell
node --check PikPak_Enhancement_Master.user.js   # 语法检查，必须 exit 0
git status --short                              # 确认只改了预期文件
git diff --stat                                 # 控制改动范围
```

- 改动了重命名、删除、扫描类逻辑时，至少验证：正常路径、空选择、重名/超长拦截、资源管理器保护名单生效、移动端菜单可用。
- 改动了 i18n 时必须确认 6 个语言文件键一致；`i18n/manifest.json` 版本号已递增。
- `.dsh/`、临时测试脚本、备份文件一律不要提交。

## 5. 提交与推送

- 提交信息**不要**带「本地修改」「本地功能」这类自我标注前缀，直接写清楚这次改了什么，格式为 `<类型>：<简述>`，类型取 `新增` / `优化` / `修复` / `调整` / `文档` / `chore`，例如：`新增：清理图片文件（递归扫描+批量删除）`、`调整：文件重命名拆分名称与后缀输入`。
- 不写「本地」「个人」等暗示"这是私有改动"的措辞，提交历史应像正常功能迭代一样可读。
- 历史提交保持原样，不因本约定重写已有提交。
- 一次提交只做一件事；合并上游的提交与个人功能提交分开。
- 推送：`git push origin main`。
- **禁止** `git push --force` 到 `upstream`；不要把个人功能推到上游仓库；除非明确要求，也不要向上游提 PR。

## 6. 明确不做的事

- 不删除上游 README 的章节、不删减 i18n 语言、不移除致谢。
- 不因个人功能改动上游 API 调用结构、缓存键或配置 schema；必须改时同步写迁移逻辑并在 README 登记。
- 不在没有明确指示时升级版本号、重排文件结构或做大范围重构。
- 不提交任何账号凭据、Token、私人链接或测试数据。

## 7. 脚本猫调试（sctl）

本仓库脚本在浏览器里调试走 sctl 外部接入；完整环境与命令说明见 `D:\Code\ScriptCat\AGENTS.md`，细节冲突时以 `sctl <命令> --help` 为准。

- 开工先 `sctl status` 看 daemon 与扩展连接。daemon 没跑时，在当前会话用**受管后台任务**运行 `sctl serve` 并记下任务 id（不要用 `Start-Process` 脱离会话启动，也不要 `sctl service enable`）；8643 已有 daemon 时不重复启动。
- `extension connected: false` 时提醒用户手动打开「脚本猫 → 设置 → 工具 → 外部接入 → 开启/接入 sctl」，等用户明确说已连上再查，不要反复轮询。
- 常用：`sctl scriptcats -o json`、`sctl get`、`sctl get <uuid> -o source --lines 100-250`、`sctl grep <uuid> <query>`、`sctl logs <uuid> --since 10m`、`sctl run <uuid>`（后台/定时脚本，会真实执行）；安装/更新本地脚本 `sctl install <文件>`，内容锚定编辑 `sctl edit <uuid> --replace 'old' --with 'new'`。
- 本脚本约 4 MB，超过 ScriptCat 外部接入 2 MiB 的 `maxSourceBytes` 限制，`sctl install` / `sctl edit` 会报 `PAYLOAD_TOO_LARGE`。遇到这种情况不要折腾调试壳或其他绕过方式，直接提醒用户手动更新脚本即可。
- 本机脚本猫是**直接授权**：`sctl install` 可能打印等待授权后超时，但不代表没装上，以 `sctl get <uuid> -o json` 的 `version` / `updatedAt` 为准，不要叫用户找弹窗或立刻重试安装。
- 改已装脚本前先 `sctl get` 确认身份：`@name` + `@namespace` 不变，页面脚本与后台/定时脚本不能同身份互转；不改/不跑用户其它已装脚本，删除前先问用户。
- 配对码、Cookie、Authorization 等凭据不要写进对话、文件或日志。
- 页面自动化（`sctl page` / `sctl debug` / `sctl tabs`）需要 sctl Browser，本机未安装/未配对，暂不可用。
