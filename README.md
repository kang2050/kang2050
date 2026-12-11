## 万康 · AI 落地工程师

把 AI 做成每天真的在用的工具：需求梳理、方案设计、开发、部署、运维都能做。

- **方向**：AI 解决方案 / 落地工程（FDE）
- **技术**：Python · TypeScript · Swift / SwiftUI · Docker · Linux 服务器运维 · 大模型 API · Agent 与 MCP 工具编排
- **背景**：开发之外也做新媒体运营和影视制作，能把技术方案讲成业务听得懂的话

### 代表项目

| 项目 | 做了什么 | 技术 |
|---|---|---|
| **工作看板 WorkDashboard** | 本地优先的 macOS 项目工作台：扫描本机所有项目，把 Git 状态、部署地址、项目元数据、工作日志、规则手册和代码关系图收进一张桌面看板；配套 MCP 服务，让 AI 编程助手能读写项目现状、接力干活 | Swift · Python · MCP |
| **向云端** | iOS 移动终端：手机直连自己的服务器，远程驱动 Claude Code / Codex 等编程 Agent 干活，另有网页工作台 | Swift · SSH |
| **vclip 剪辑内核** | 给 AI 用的剪辑引擎：Agent 写一份时间线 JSON，FFmpeg 合成成片，没有界面、接口就是数据 | Python · FFmpeg |
| **冷存 gdrive-coldstore** | 服务器冷数据上云盘：海量小文件按目录流式打包，取单个文件只按字节范围读，不下整包；支持增量、历史版本和完整性核对 | Python · rclone · SQLite |
| **直播助手** | 主播用的实时副驾：语音实时转写，AI 给话题和话术提示，同时录制，播完自动复盘 | Python · SenseVoice · 大模型 |
| **前额叶训练** | 注意力与执行功能训练 App，训练方法来自循证认知科学研究，iPhone 和 Mac 双端 | Swift · SwiftUI |
| **AI 桌宠** | 一张宠物照片生成专属桌面宠物：AI 生成形象，视频模型生成动作再转成序列帧 | Tauri · 图像/视频生成模型 |
| **PawsMeme** | 把宠物照片变成专属表情包的微信小程序 | 小程序 · 图像生成 |
| **SmartFile** | 本地 AI 文件整理：用本机大模型理解文件内容，自动改名归档，文件不出电脑 | Electron · React · Ollama |
| **Wi-Fi Sense** | 用 Wi-Fi 信号（CSI）做室内人体感知的演示平台：2D/3D 户型图、多点协同、呼吸检测与定位 | React · TypeScript · Python |

此外还有十几份开源项目源码拆解和技术调研笔记，涵盖多 Agent 系统、异步编程 Agent、AI 设计工具等。

> 代码仓库都是私有的。面试时可以现场演示，也可以临时开放只读权限。
