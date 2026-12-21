# Gemini Web Remote MCP Blueprint (`gemini-web-mcp-blueprint`)

> **来拿走这个 MCP 蓝图，榨干 Gemini 网页端几万美刀的 Carbon 额度。**
>
> 不打包黑盒 npm 插件让你盲装——本仓库是一份**纯架构图解 + 完整协议契约 + Agent 可执行 `SKILL.md` 施工规格书**。

---

## ⚡ 15 分钟一键复现用法（推荐）

因为这座桥要在公网连进你自己的开发机、接管本地工作区与测试终端，**运行别人编译好的黑盒代码本身就是安全隐患**。最稳妥的做法，是把踩平了全部深坑的架构蓝图直接喂给你自己的本地编程 Agent：

> **把本仓库丢给你的 `Claude Code` / `Codex` / `Antigravity`，直接对它说一句：**
>
> ```text
> 按本仓库 SKILL.md 帮我在本地搭通 Gemini 网页端远程 MCP 桥
> ```
>
> 15 分钟内，它就会在你眼皮底下生成一套 **100% 透明、所有源代码归你所有、自带 8 组 Vitest 安全验收用例**的远程 MCP 桥。

---

## 📊 为什么是这个蓝图？算力实盘账本（`18.4%` vs `3%`）

社区重度 Agent 实盘统计（如 `tokenusage.dev`）已经测出：`Google AI Ultra 20x`（`$199.99/月`）**光是 `Antigravity`（反重力）单独一个池子**，按常规高缓存命中跑下来，每月的等效 API 算力就已经在 **`~$10,000 / 月`** 量级（我们自己拉了 40 小时 `5,004` 步、`94.59%` 缓存命中的真实账本折算，同样印证了这个量级）。

但真正吃灰的大池子在反重力外面——`gemini.google.com` 网页端走的是**完全分开、按对话轮次计费的独立额度池**：

| 通道 / 池子 | 实盘负载 | 真实周额度扣血 | 等效耐烧度 / 月算力估算 |
| :--- | :--- | :---: | :--- |
| **Claude Opus 5.5 (IDE)** | 密集跑 6 趟工程审修 | **`-44%`** (`60% -> 16%`) | 极易触周限流 |
| **Antigravity Gemini 池** | 40 小时高强度 (`5,004` 步) | **`-18.4%`** (`100% -> 81.6%`) | 社区实测单池约 **`~$10,000 / 月`** |
| **Gemini 网页端 `4 Carbon` + 远程 MCP 桥** | **连干 27 单真实生产重活**（含跨文件改码、18 分钟全量测试、多轮盲审与对账） | **仅掉 `3%`** | **耐烧度为反重力 `4~6 倍` · 独立池躺着 `$30,000+ / 月` 算力** |

![订阅算力账本与 6 家同题盲审擂台对比图](./assets/01_quota_and_benchmark.png)

同题 6 端盲审实测也证实：**网页端 `4 Carbon` 与 IDE 侧能力一模一样甚至看得更细**（同一笔动钱业务提交，网页端 `4 Carbon` 25 分钟交卷，抓齐必抓漏洞还多挖 2 条边界问题，全部临时库实跑复现、0 误报），以前慢或只能空谈，纯粹是没给它接上本地工具之手。

---

## 🧱 5 步复现总览

1. **StreamableHTTP + 零端口内网穿透**
   使用 `@modelcontextprotocol/sdk` 的 `StreamableHTTPServerTransport` 仅监听 `127.0.0.1:8787/<MCP_PATH_SECRET>/mcp`（裸路径统一返回空 body `404`），通过 `cloudflared` Named Tunnel 映射到 `https://bridge.example.com/<MCP_PATH_SECRET>/mcp`，无需公网 IP 或路由器端口映射。
2. **一次性配齐 OAuth 2.1 六端点 + 防掉线补丁**
   按 RFC 9728 / 8414 / 7591 实现完整发现（path-aware `/.well-known/*`）、动态注册、授权与令牌交换；`/oauth/token` 同时支持 **PKCE** 与 **`client_secret_post`** 表单传参（防网页端静默拒连），并为 `refresh_token` 加上 **120 秒持久化重放宽限窗**（防多标签页并发刷新报 `400 invalid_grant` 踢下线）；所有端点默认隐藏在 `32+` 位随机前缀 `/<MCP_PATH_SECRET>/` 下（可选叠加 Cloudflare Access 策略作纵深防护）。
3. **4 组最小核心工具 + 多工作区路由扛住 90% 工程重活**
   `list_projects` + 全工具必选 `project`（支持 `WORKSPACE_ROOTS` 多仓隔离）；`list_dir` / `read_file` / `search_text`（默认跳过 `node_modules` / `.git`，500 条/500 行封顶 + 带行号输出 + 只读搜索免弹窗）、`edit_file` / `edit_files` / `create_file`（词法 + `realpathSync.native` 防软链 + 同文件多处原子批量改码 + 覆写自动备份 + `[已打码]` 拒写）、`job_start(wait_seconds: 0..25)` / `job_status` / `job_list` / `job_stop`（短命令单次往返 + `detached` 独立进程组 `-pid` 强杀 + `/tmp/mcp-job-<uuid>` 净室）、拆分式 `git_read`（只读免弹窗，支持直查 `_worktrees/`）与 `git_write`（写操作锁死 `_worktrees/`）。
4. **零驻留异步派活**
   通过独立浏览器 Profile 在 `gemini.google.com` 任务模式挂载自定义连接器 `@RemoteBridge`、下发工单 `JOB.md`；确认云端开始生成后即刻释放临时窗口，本机 0 标签页常驻内存占用。
5. **本地三步收口验补丁**
   云端只输出 `REPORT.md` 与 `patch.diff`；本地先只打 `tests/*` 亲眼见红灯复现，再全量打补丁过 `npm test` + `tsc`，最后跨模型独立审查合入 `main`。

![远程 MCP 零驻留异步施工架构图](./assets/02_remote_mcp_architecture.png)

---

## 🛡️ 安全哲学：代码早就发给模型厂商了，钥匙放哪、门开多大才是边界

不管用本地 CLI、桌面 IDE 还是网页端，源码上下文都要送往云端推理服务器。真正守住本机安全底线的，是**写死在运行时代码里的三道硬门槛**（不靠提示词口头嘱咐）：

- **Gate 01 · 净室与四路流式打码**：子进程剥离桥自身 `.env` 密钥，只留 6 个基础环境变量并重定向 `HOME` 与 `TMPDIR` 到 `/tmp/mcp-job-<uuid>`；直接拒读 `.env` / `.ssh` / `*.pem`；文件读取、终端输出、搜索结果、任务日志四路出口全部按行缓冲与流式 UTF-8 遮蔽真凭证为 `[已打码]`，写入端一旦检测到 `[已打码]` 立即报错拒绝落盘。
- **Gate 02 · 双重防逃逸与可逆施工**：词法检查 + `fs.realpathSync.native` 堵死软链逃逸；内置只读 `search_text` 与 `rg`/`grep` 均禁用 `--hidden` / `--no-ignore` / `-u` 等穿透参数；主仓只读，`git_write` 限 `_worktrees/` 且覆写前自动备份原文件。
- **Gate 03 · 远端与高危红线锁死**：桥内代码层禁用 `remote` / `fetch` / `pull` / `config`、`git` 子命令前全局选项（如 `--no-pager` / `-C` / `--git-dir`）、`curl` / `wget` / `nc` 等裸网络二进制、`env` / `find -exec` / `xargs` / `osascript` 等执行包装器、系统代理改动命令及交互式 SSH（basename 一律先小写化——APFS 大小写不敏感，`/usr/bin/CURL` 是真实存在的可执行文件）；`git push` 只放行 `push origin <前缀>/<名>` 精确形状（前缀限 `wt|feat|fix|docs|chore|refactor|perf|test`；零 flag、只认 `origin`、禁 force / 禁 main / 禁 refspec）并强制 `-c core.hooksPath=/dev/null`，`gh` 只放行 `pr create/view/list/diff/checks`（拒收 `--body-file`，凭据用 `.env` 里一枚 fine-grained PAT 注入 —— 仓库选择只勾你交给 Gemini 的仓库，加仓库改勾选即可、无需重发 token，机器级 `gh auth` 登录不可达）；子进程 `HOME` 重定向到任务私有临时目录，`~/.ssh`、`~/.config/gh`、`~/.gitconfig` 一律够不着。解释器（`node` / `python3` / npm scripts）保留放行，绝对路径读 + 出网的残留风险如实记录在 SKILL.md，根治靠 OS 级沙箱。

![自举修桥与三道运行时安全门槛](./assets/03_security_gates.png)

---

## 📁 仓库结构

```text
gemini-web-mcp-blueprint/
├── README.md                               # 算力账本、架构总览与 Agent 一键喂饭入口
├── SKILL.md                                # 给 Claude Code / Codex / Antigravity 读的完整施工规格书
└── assets/
    ├── 01_quota_and_benchmark.png          # 订阅算力账本 vs 6 端同题盲审成绩单
    ├── 02_remote_mcp_architecture.png      # 远程 MCP 零驻留异步施工与复现架构
    └── 03_security_gates.png               # Dogfood 踩坑自举与三道运行时安全门槛
```
