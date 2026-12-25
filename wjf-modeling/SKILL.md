---
name: wjf-modeling
description: 凡涉及独立或精细 3D 建模需求（模型、道具、武器、建筑、角色等，不含简单白盒占位几何体）时使用此 Skill。条件允许时统一执行「Antigravity 出需求与示意图 → 调用 Codex CLI（Astra 6.3 High）+ Blender MCP 建模 → Antigravity 视觉验收与返工」闭环工作流。
---

# WJF Modeling（Antigravity + Codex CLI + Blender MCP 建模工作流）

当任务涉及 3D 建模需求且本地环境条件允许时，统一采用本 Skill 规定的分工与验收闭环：**Antigravity 负责需求规格、示意图、视觉验收与返工决策；Codex CLI（Astra 6.3 High）+ Blender MCP 负责实际建模与渲染导出**。

## 适用边界与授权

- **适用范围**：独立/精细 3D 模型资产制作与返工（武器、道具、站点、建筑、角色部件等）。
- **默认排除**：无需精细网格的极简白盒占位几何体（例如引擎内少量原生几何方块）默认不走 Blender 流程；若存在歧义先与用户确认。
- **授权纪律**：严格遵循全局只读规划与执行授权规则。未获执行授权前，只做前置条件核查、规格对齐与计划输出，不生成落盘示意图、不调用 Codex CLI、不改动 Blender 场景或项目文件；获得执行授权后再进入实施闭环。

## 前置条件核查（“条件允许”判据）

进入建模前须只读核查以下 3 项条件：

1. **定位本机 `codex.exe`（严禁硬编码会随更新变化的 WindowsApps 版本号）**：
   按以下优先级动态解析可执行文件路径：
   - `Get-Command codex`（若已加入 `PATH`）
   - 最新 `C:\Program Files\WindowsApps\OpenAI.Codex_*\app\resources\codex.exe`
   - 最新 `$env:USERPROFILE\.vscode\extensions\openai.chatgpt-*\bin\windows-x86_64\codex.exe`
   - `$env:USERPROFILE\.codex\.sandbox-bin\codex.exe`
2. **Codex 已配置 Blender MCP**：确认 `$env:USERPROFILE\.codex\config.toml` 中存在 `[mcp_servers.blender]` 配置。
3. **本地 Blender 与 MCP 服务可达**：确认本地 Blender 已启动，且 Blender MCP 监听端口（默认 `127.0.0.1:9876`）TCP 连通。

> 若任一条件不满足，**禁止静默跳过或私自改用其他建模方案**；应明确报告缺失项（例如提醒用户打开 Blender 并开启 MCP Server），等待用户补齐环境或明确指示降级路径。

## 标准 4 步工作流

### 1. 出需求规格与参考示意图（Antigravity）

- **明确建模规格**：
  - 模型用途、目标美术风格与关键视觉特征；
  - 目标尺寸与比例基准、坐标轴朝向与原点/底面贴地约束（如导入 Roblox 需明确 Stud/米尺度、正面朝向与底面 `Y = 0`）；
  - 部件拆分层级（静态整体 vs 需独立运动的部件/挂点）、材质色彩方案与面数预算；
  - 交付目录与文件格式（`.blend` 源文件 + `.glb` / `.fbx` 等目标导出格式）。临时示意图、验收图与中间文件一律写入当前项目约定的临时目录（如 `AI/Gemini/scratch/<建模主题>/`），严禁写入系统 `%TEMP%`。
- **生成并自检参考示意图**：
  - 使用 `image-generator` 生成清晰的参考示意图（优先正视/三视图或结构清晰的主视角，避免背景杂乱与透视畸变）。
  - 使用 `read_file` 自检生成图，确认结构、比例与意图无误导后再交给 Codex；如示意图本身跑偏，先重新出图再进入建模。

### 2. 调用 Codex CLI（Astra 6.3 High）+ Blender MCP 建模

- **端口串行独占（硬约束）**：Antigravity 的 `blender` MCP 与 Codex 的 `blender` MCP 共用同一本地 Blender 实例（默认 `localhost:9876`）。**Codex 运行期间，Antigravity 严禁同时调用自身 `blender` MCP 工具**。
- **固定模型与推理档位**：
  - 默认使用 `-m gpt-6.3-astra --effort high`；
  - 若命中的 `codex.exe` 为不支持 `--effort` 的旧版本，自动回退为 `-m gpt-6.3-astra -c model_reasoning_effort="high"`。
- **标准调用参数要点**：
  - `-i <示意图路径>`：附带步骤 1 自检通过的示意图；
  - `-C <工作目录>`：指定项目或任务目录；如该目录尚未加入 Codex 信任列表且当前处于已授权执行范围，附加 `--trust` 以允许启动 MCP；
  - `-o <codex_report.md>`：保存 Codex 最终交付报告；
  - `--json`：将 JSONL 事件流重定向到临时日志文件，从中提取本次 `session_id` / `thread_id` 供返工使用。
- **Prompt 必含交付要求**（传给 Codex）：
  1. 严格按需求规格与附带示意图，通过 `blender` MCP 建模；不得擅自简化关键结构或偏离尺寸/原点约定；
  2. 建模完成后保存 `.blend` 源文件，并按要求导出目标格式（`.glb` / `.fbx`）到指定输出目录；
  3. 在 Blender 中使用统一灯光与干净背景渲染导出**多角度验收 PNG** 到输出目录（至少包含：**正面、侧面、顶视、3/4 透视**；复杂结构补充背面、局部细节或线框叠加图）；
  4. 最终摘要中列出：场景对象清单、实际世界包围盒尺寸、总三角面数、材质清单以及所有保存/导出文件的完整路径。

### 3. 独立视觉与规格验收（Antigravity）

- **必须亲眼验图，严禁轻信文本自评**：
  - 使用 `read_file` 逐张查看 Codex 导出的全部多角度验收图；
  - 仅在 Codex 进程已完全退出、Antigravity 侧 `blender` MCP 插件协议兼容且确需补充视角或核对场景树时，按需补充调用 `blender` MCP（`look` / `get_scene_info`）。
- **逐项验收清单**：
  1. **外观与剪影**：主体轮廓、比例与关键结构是否符合需求与示意图；
  2. **几何质量**：有无明显穿模、悬空、破面、倒置法线、棱角/平滑着色异常；
  3. **工程规格**：包围盒尺寸、朝向、原点/底面贴地、部件拆分层级与面数是否满足约定；
  4. **材质与表现**：颜色、粗糙度/金属度与风格是否协调（不留默认灰模或缺失贴图）；
  5. **交付完整性**：`.blend`、导出资产文件与验收图均已落盘且非空。
- 给出明确结论：**验收通过** 或 **退回返工**（逐条写清问题、对应视角证据与可执行的修改目标）。

### 4. 定向返工与止损上限

- **定向续聊返工**：
  - 验收不通过时，优先使用步骤 2 记录的 `session_id` 调用：
    `codex exec resume <SESSION_ID> -m gpt-6.3-astra --effort high`（必要时通过 `-i` 附加标注图或补充参考图），仅修改验收清单中指出的缺陷，并要求覆盖/递增保存新版本 `.blend`、导出文件与新一轮多角度渲染图。
  - **严禁盲用 `--last`**（防止误接桌面端并发的其他 Codex 会话）。
  - 若 `resume` 失败，则新开会话并显式传入当前 `.blend` 文件路径、原示意图与本轮缺陷清单。
- **止损上限（建议值：连续自动返工最多 3 轮）**：
  - 每次返工后必须重新执行步骤 3 验收；
  - 若连续 3 轮自动返工后仍未达标，或遇到 Codex 沙箱/MCP 协议/Blender 崩溃等阻塞，立即停止重试，携带最新多角度验收图、未解决问题清单与可选调整方向向用户汇报。

## 交付报告

验收通过后，向用户简明汇报：
- 最终 `.blend` 源文件、导出模型文件、示意图与多角度验收图路径；
- 实测规格（包围盒尺寸、面数、部件结构、返工轮次）；
- 验收已覆盖项与尚未在目标引擎（如 Roblox Studio）实机核验的遗留项（如后续需要导入引擎，按对应项目的资产/预制体规则衔接）。
