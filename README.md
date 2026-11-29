# 多领域智能问答平台（school_creativity）

> 人工智能学院专业见习 · 小组重做项目
> 基于 RAG（检索增强生成）+ 模型自主 Function Calling 的多领域智能体问答系统

## 组员快速入口（拉取后先看这里）

| 你是 | 现在要做什么 | 先读哪里 |
|---|---|---|
| ① 宋鑫如 | 知识库、前端、真实工具轨迹**全部已完成并推送**（`bd864e9`）；**现在补截图**（终端三条 + 六模式 + 智能体轨迹） | `任务分配.md` 第三节「① 宋鑫如」 |
| ② 沙英 | `llm.py` 的 TOOLS / `tool_calls` 循环 / `agent_answer()` **已完成并推送**（`7db8858`）；无需再改，配合 ④③ 回归即可 | 契约文档第四节（实现说明） |
| ③ 蒋意 | `/chat` `/stats` `/search` `/agent` **全部已完成并推送**（`8816d05`）；**直接 `git pull`，不要重复做、不要再改 `app.py` / `templates/index.html`** | 契约文档第五节 |
| ④ 陈艳 | 后端与前端已就绪，**现在即可做**公网回归、六模式与真工具轨迹截图 | `任务分配.md` 第三节「④ 陈艳」 |
| ⑤ 赵敏灵 | 创新点里「工具调用」改讲**模型自主 Function Calling**（已落地）、补材料、核对文档口径 | `任务分配.md` 第三节「⑤ 赵敏灵」 |

> 完整的逐人清单、状态标记与动手顺序见根目录 **`任务分配.md`**。真智能体已按《真智能体_技术交接与接口契约.md》实现，该文档现作为工具名 / 入参 / 返回格式与降级约定的留档。
> **提交前须经小组确认**：不要 `git add .` 一把梭，只 `git add` 自己改过的文件；`chroma_db/` 运行时二进制、明文 API Key、`.env` 不要提交。

## 一、项目简介

本项目在"校园制度问答系统"的基础上，将单一校园知识库升级为**多领域知识库问答平台**。系统把不同领域的制度文档切片段、向量化后存入向量数据库；用户提问时先从知识库检索相关片段，再把"问题 + 参考资料"交给大模型生成答案，并标注答案来源。

- **7 个领域**：校园制度、考试制度、企业规章、法律条文、交通出行、网络与信息安全、医疗健康
- **19 份文档 / 234 个片段**（入库统计）
- **领域隔离检索**：可限定在单一领域内检索，不串库
- **无依据拒答**：知识库中没有依据时回答"暂无相关说明"
- **网页前端**：启动页 + 六大模式（智能问答、智能体·工具调用、制度速查、办事流程、制度时间线、数据看板），看板与检索均接真实接口

## 二、技术栈

| 层次 | 技术 |
|---|---|
| 向量模型 | BAAI/bge-small-zh-v1.5（首次启动自动下载并缓存到本机） |
| 向量数据库 | ChromaDB（索引已随仓库提交，无需重建） |
| 大模型 | 智谱 GLM（OpenAI 兼容接口，`glm-4-flash`） |
| 后端 | Python 3.11 + Flask |
| 前端 | 单文件 HTML + JavaScript，自包含、零外部依赖 |
| 部署 | 华为云 ECS + systemd + Nginx 反向代理 |

## 三、项目结构

```
school_creativity/
├── config.py          # 领域配置 DOMAINS、模型/API 配置、切片参数
├── rag.py             # 按领域加载、切片入库、领域隔离检索、统计
├── llm.py             # 大模型调用、领域自动路由（第二位负责）
├── main_cli.py        # 命令行验证（第二位负责）
├── app.py             # Flask 后端：/ /health /chat /stats /search
├── templates/
│   └── index.html     # 前端页面（① 负责，启动页 + 六大模式）
├── data/              # 7 个领域的 19 份 txt 文档
│   ├── campus/  exam/  company/  law/
│   └── traffic/ cyber/ medical/
├── chroma_db/         # 向量库（234 片段，已入库，不用重新 build_index）
└── requirements.txt   # 依赖清单
```

> `templates/index.html` 与 ① 本地的 `前端界面/index.html` 是同一份文件，只是放进 `templates/` 供 Flask 渲染；仓库里只保留这一份，避免两处副本不一致。
>
> 仓库根目录另有：`README.md`、`任务分配.md`、`上传及拉取指令.md`、**`API配置.md`**（共享 Key 与环境变量说明），以及 `文档/`（实验报告 / 排错记录 / 平时作业照片）。**`API配置.md` 就直接放在仓库根目录，不在任何子目录里**。

## 四、核心接口

```python
import config, rag, llm

config.DOMAINS              # 领域清单：id / label / folder / color
rag.domain_stats()          # 各领域片段数，供前端看板
rag.search("加班费怎么算", top_k=3, domain="company")   # 领域隔离检索
llm.answer("加班费怎么算", domain=None)                 # 带 RAG 的回答
llm.detect_domain("劳动合同试用期")                     # 领域自动判断
```

HTTP 接口（启动 `app.py` 后，同源调用）：

| 接口 | 方法 | 用途 |
|---|---|---|
| `/` | GET | 返回前端页面 |
| `/health` | GET | 健康检查，返回 `{"status":"ok"}` |
| `/chat` | POST | 问答，支持 `q` / `domain` / `history`（多轮），返回 `answer` / `refs` / `history` |
| `/stats` | GET | 数据看板：7 领域片段数 + 文件数 / 条款数 / 切片参数 |
| `/search` | POST | 制度溯源：真实向量检索，返回命中片段与出处 |
| `/agent` | POST | **真·智能体（已实现）**：模型自主 Function Calling，返回 `answer` / `refs` / `trace` / `history` / `mode`；`mode=function_calling` 表示真实工具调用，`mode=fallback` 表示已自动降级到确定性 RAG。契约见 `school_creativity/真智能体_技术交接与接口契约.md` |

## 五、安装与运行（组员可直接复制）

### 一次性准备

```powershell
git clone https://gitee.com/Sstars-1/atlas-qa.git
cd atlas-qa\school_creativity
py -3.11 -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

**已经 clone 过的组员**：不用重复装环境，只需更新代码。在仓库根目录（`atlas-qa`）执行 `git pull`，再 `cd school_creativity` 启动即可。若本地有未提交改动，先按 `上传及拉取指令.md` 处理，别 `git add .`。

### 每次启动（两步，缺一不可）

```powershell
# 当前目录是 atlas-qa\school_creativity；API配置.md 在上一级（仓库根目录）
$env:LLM_KEY = "从 ..\API配置.md 里复制那一串"
py -3.11 app.py
```

浏览器打开 `http://127.0.0.1:8002`，点「开始问答」进入主界面。

### 验收：确认真的跑起来了（3 步）

```powershell
# 1. 页面：浏览器打开后应看到玻璃立方体启动页，点「开始问答」进入六模式主界面

# 2. 数据看板是真的：应返回 234 片段 / 19 份 / 2114 条款
py -3.11 -c "import requests; print(requests.get('http://127.0.0.1:8002/stats').json()['total_chunks'])"

# 3. 真智能体是真的：另开一个终端执行（服务保持运行）
py -3.11 -c "import requests; d=requests.post('http://127.0.0.1:8002/agent',json={'q':'宿舍几点断电','history':[]}).json(); print('mode:',d['mode'],'| 工具调用:',len(d['trace']),'次 |',[t['tool'] for t in d['trace']]); print('答案:',d['answer'][:60])"
```

- 第 3 步看到 **`mode: function_calling` 且工具调用 ≥1 次**（通常是 `search_regulations`）= 真·智能体跑通 ✅
- 看到 `mode: fallback` = API Key / 网络 / 限流导致自动降级，**页面不空屏**，检查 `$env:LLM_KEY` 后重试
- 前端「智能体·工具调用」模式提问后，应出现真实工具卡（工具名 + 参数 + 耗时）和右侧轨迹面板；这一屏就是答辩要截的图

> **首次启动会慢一点**：`rag.py` 导入时要加载 `BAAI/bge-small-zh-v1.5`，无本机缓存时会通过 `https://hf-mirror.com` 下载约 90MB，之后缓存在 `~/.cache/huggingface/hub/`，可离线运行。**没网且没缓存时 `app.py` 会起不来**。另外即使已有缓存，每次启动仍会向 HF 发一次版本检查请求，镜像偶发 429 限流时会自动重试、多等 20–30 秒，属正常现象，不要手动中断。
>
> **不要漏了 `$env:LLM_KEY`**：`config.py` 只认环境变量，不会去读 `API配置.md`（就在仓库根目录，不在 `school_creativity/` 里）。不设置的话页面能开，但一问就返回「鉴权失败（401）」。环境变量只在当前终端有效，新开窗口要重新设一次。

### 可选：命令行验证 / 重建索引

```powershell
py -3.11 main_cli.py "加班费怎么算"
py -3.11 -c "import rag; print('入库片段数:', rag.build_index())"
```

`chroma_db/` 已随仓库提交（234 片段），**正常情况不需要执行 `build_index()`**；只有改了 `data/` 里的 txt 或切片参数时才需要重建。

### 常见报错

| 现象 | 原因 / 处理 |
|---|---|
| `鉴权失败（401）` | 没设 `$env:LLM_KEY`，或 Key 已失效 |
| 启动时卡在下载模型 / 报连接错误 | 首次需联网下载嵌入模型，检查网络与 hf-mirror 是否可访问 |
| 日志出现 `429 / Rate limited / Waiting …s before retry` | hf-mirror 限流，等它自动重试完即可；模型已缓存过时，可设 `$env:HF_HUB_OFFLINE=1` 跳过联网检查，启动更快 |
| `/stats`、`/search` 返回 404 | 拉到的是旧版本，先 `git pull` 更新 |
| `pip install` 报版本冲突 | `requirements.txt` 是完整锁版；可先只装 `flask chromadb sentence-transformers requests` 再逐个补 |
| 页面能开但显示「演示态」 | 直接双击了 `index.html`（`file://`），此时自动降级为静态演示；要真实数据请走 `app.py` 的 `http://127.0.0.1:8002` |
| `/agent` 返回 `mode: fallback` 或智能体页显示「已降级」 | 大模型 Key 未设 / 401 / 429 / 断网，系统自动回退 `/chat`，属预期保命行为；设好 `$env:LLM_KEY` 后可恢复真工具调用 |
| 8002 端口被占用 | 关掉已开的 `app.py` 终端再启动 |

## 六、创新点

1. **可插拔知识源**：新增领域只需建文件夹 + 放 txt + 在 `DOMAINS` 加一行，不改核心代码。
2. **领域隔离检索**：每段文本带 `domain` 标签，检索可严格限定单领域。
3. **差异化切片**：不同领域可按文档类型调整 `CHUNK_SIZE` / `CHUNK_OVERLAP`。
4. **领域自动路由**：根据用户问题关键词自动判断领域（无需额外模型）。
5. **真·智能体工具调用（已实现）**：模型自主决定调用 `search_regulations` / `domain_stats` / `detect_domain`，前端「智能体·工具调用」模式渲染真实调用轨迹（工具名 / 参数 / 耗时 / 结果）；区别于前端写死顺序的确定性编排，且 API 异常时自动降级不空屏。分工与契约见第七节与 `真智能体_技术交接与接口契约.md`。

## 七、小组分工

> 修订版（2026-11-24 下午）：**前端页面由 ① 宋鑫如负责（本人任务，已交付）**，③ 蒋意只做后端并从 `templates/` 拿页面；② 沙英已交付；**真·智能体（Function Calling）全链路已按各自职责实现并推送**（② `7db8858` → ③ `8816d05` → ① `bd864e9`）。完整的「原任务 + 新增任务」清单见根目录 `任务分配.md`。

| 序号 | 姓名 | 原任务 | 新增任务 |
|---|---|---|---|
| ① | 宋鑫如 | RAG 知识库模块：文档、config.py、rag.py、切片入库、参数调优（已完成） | **前端页面 `index.html`**（启动页 + 六大模式 + 真实接口接线 + 全面板实时联动 + 品牌多领域改名 + 字号加强，**已完成**）；智能体接 `/agent` 真实 `trace`（**已完成**，`bd864e9`） |
| ② | 沙英 | LLM 调用 + CLI：llm.py、main_cli.py、接口调试、命令行验证（已完成） | **真·智能体**：`llm.py` 注册 TOOLS + 处理 `tool_calls` 回填循环 + 新增 `agent_answer()`（**已完成**，`7db8858`；六类异常原句一字未改） |
| ③ | 蒋意 | ~~index.html 前端~~、app.py、本地联调、requirements.txt | `/chat`（多轮）、`/stats`、`/search`、静态数据换真接口（**均已完成，① 协助**）；**`/agent`**（**已完成**，`8816d05`，含降级兜底） |
| ④ | 陈艳 | 华为云部署 + 集成测试：云资源、服务器配置、systemd、Nginx、截图采集 | 部署带上新前端资源、新接口回归、六模式公网截图、`/agent` 轨迹截图 |
| ⑤ | 赵敏灵 | 文档与汇报：排错记录、作业文档、实验报告、演示材料、云资源释放提醒、答辩 | 新功能说明与截图、创新点里「工具调用」改讲**模型自主 Function Calling**、演示动线、文档口径核对 |

> 现状（2026-11-24 下午）：**①②③ 的任务全部完成并推送**。链路依次为 ② `7db8858`（TOOLS / `tool_calls` 循环 / `agent_answer()`）→ ③ `8816d05`（`/agent`）→ ① `bd864e9`（前端接真实 `trace` + 多领域品牌改名 + 字号加强）。**所有人直接 `git pull` 即可，不用再改 `app.py` / `llm.py` / `templates/index.html`，也不要重复做已完成项**；剩余工作为 ④ 的部署与截图、⑤ 的材料与答辩。

**两件已定的事**：① 前端由 ① 出、③ 不要再另写一份 `index.html`（**已落实**）；② **做真·工具调用**（2026-11-24 决定），三人已按 `school_creativity/真智能体_技术交接与接口契约.md` 对齐工具名 / 入参 / 返回格式，**按各自职责只改自己的文件**（**已落实**）。详见 `任务分配.md` 第五节。

> 动手顺序（前三步已完成 ✅）：② 改 `llm.py`（`7db8858`）→ ③ 加 `/agent`（`8816d05`）→ ① 前端渲染 `trace`（`bd864e9`）→ ⬜ ④ 公网回归截图 → ⬜ ⑤ 写进材料。任一环异常时自动降级到现有 `/chat`，不空屏。

---

> 本仓库为小组见习项目代码库。根目录 `API配置.md` 中的共享免费 Key 仅供本组实训使用；请勿把自己个人的付费 Key、`.env` 或 `env.ps1` 提交进仓库。
