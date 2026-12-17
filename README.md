<div align="center">

# 程涵 · Han Cheng

**AI 应用开发 · Windows 工具 · 应用安全**

武汉大学 · 网络安全本科 · 2029 届<br>
[han818419@gmail.com](mailto:han818419@gmail.com) · [@mayb-00](https://github.com/mayb-00)

</div>

我用 C# 开发 Windows 桌面工具，也参与 Python 后端的安全与隐私工作。我尤其关心用户点击「退出」或「删除」之后发生的事：**退出应用后，还有哪些进程在运行？删除对话后，AI 还记得什么？**

这两个问题分别是我独立开发「后台透明管家」和参与「群学致知」时关注的重点。

<details>
<summary><b>English profile</b></summary>

I study cybersecurity at Wuhan University (Class of 2029). I build Windows utilities in C# and work on security and privacy in Python backends. Two questions have shaped my recent work: what keeps running after you quit an app, and what does an AI assistant remember after you delete a conversation?

#### Selected work

**[Background Transparent Manager](https://github.com/mayb-00/Background-Transparent-Manager)** · Independent project · C# / .NET 10 / WinForms

I built a Windows 11 utility that matches startup entries, services, scheduled tasks, and running processes to the apps that own them. It distinguishes quitting from minimizing to the system tray, backs up settings before making changes, and detects conflicts during rollback. In a test with Douyin Desktop, it reduced startup entries from **2 to 0**, cleared all known leftover processes, and restored the original settings after a reboot.

**[Qunxue](https://github.com/huyanxius/qunxue)** · Security and privacy contributor · FastAPI / React / TypeScript

Qunxue helps sociology researchers explore theories and design studies. I worked on secret isolation, CORS allowlists, and log redaction. I also defined which AI memories should be removed when a conversation is deleted and contributed to password storage, session authentication, and caching rules for authenticated requests.

#### Skills

- **Languages:** Python and C# in projects; foundational C/C++ and basic familiarity with TypeScript and JavaScript.
- **Engineering:** GitHub Flow, GitHub Actions, OpenAPI contract checks, pytest, and Vitest. When working with coding agents, I define acceptance criteria, review changes, and test locally.

</details>

## 代表项目

### [后台透明管家 · BTM](https://github.com/mayb-00/Background-Transparent-Manager)

**独立设计与开发** · `C#` `.NET 10` `WinForms` `Windows 11`

桌面软件关掉窗口后，可能只是缩到托盘，也可能在用户明确退出后仍有服务驻留。BTM 把分散在系统各处的启动入口和后台组件按应用归组，让用户能看清它们的来源，再决定如何处理。

- **识别组件归属**：扫描注册表 Run 项、计划任务、Windows 服务和活跃进程，交叉核对安装路径、数字签名与版本信息，避免仅凭进程名结束进程。
- **区分托盘与退出**：识别用户是否明确退出应用，再核验签名、桌面会话与父进程，清理残留的守护进程。
- **让修改可撤销**：界面以普通权限运行，仅在系统级变更时请求 UAC 提权。修改前备份配置并记录事务，回滚时按逆序还原，检查是否有外部修改。

> **实测｜Windows 11 · 抖音桌面版**：自启动入口从 **2 个降至 0 个**，已知残留进程全部清理；重启后可完整还原原配置。

### [群学致知 · Qunxue](https://github.com/huyanxius/qunxue)

**团队协作 · 安全与隐私工程** · `FastAPI` `React` `TypeScript`

群学致知是面向社会学研究者的 AI 科研工作台，结合研究 Agent、知识库和知识图谱，帮助研究者发现相关理论、设计研究方案。

- **对话与记忆**：设计对话删除规则，明确哪些关联 AI 记忆应随对话一并清理。
- **密钥与日志**：通过环境变量和 `.env` 隔离密钥，限制 CORS 允许的来源，对日志中的敏感信息做脱敏处理。
- **认证与缓存**：参与实现 Argon2id 密码存储，统一 Session 鉴权失败时的错误响应，并明确已认证请求的缓存规则。

## 技能与工作方式

| 方向 | 实践 |
| :--- | :--- |
| 编程语言 | 项目主要使用 Python、C#；具备 C/C++ 基础，了解 TypeScript、JavaScript |
| AI 辅助开发 | 拆解需求、明确边界与验收标准，为编程助手准备上下文，审查代码并在本地验证 |
| 工程协作 | GitHub Flow、GitHub Actions CI、OpenAPI 契约检查、pytest、Vitest |
| 系统与安全 | Windows 启动与进程机制、最小权限、Session 鉴权、CORS、敏感数据处理 |

## 其他实践

- **C / SDL2 · 2D 射击游戏**：独立实现游戏主循环、精灵移动、碰撞检测与对象清理，练习内存和游戏状态管理。
- **WHUCTF 新生赛 · Misc / Web**：参与多媒体隐写分析与基础 Web 漏洞排查。
