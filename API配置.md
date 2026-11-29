# API 配置说明

> 代码文件（config.py 等）里不存放明文 API Key，统一在这里记录，config 运行时从环境变量读取。

## 智谱 BigModel（大模型）

- LLM_BASE：`https://open.bigmodel.cn/api/paas/v4`
- LLM_MODEL：`glm-4-flash`
- LLM_KEY：`585dbef245d84f28b916ef4544f932a8.U1YPL1BRJhC4DN0V`

## 怎么让代码读到 Key

方式一：在运行终端里先设置环境变量（PowerShell）：

```powershell
$env:LLM_KEY = "585dbef245d84f28b916ef4544f932a8.U1YPL1BRJhC4DN0V"
```

方式二：把上面这行写进一个本地脚本，运行前先执行（脚本不要提交到仓库）。

## 其他说明

- 这是个免费额度的 Key，仅用于本小组实训；请勿把自己个人的付费 Key 提交进仓库。
- 嵌入模型 `BAAI/bge-small-zh-v1.5` 由 `rag.py` 在导入时通过 `SentenceTransformer` 加载：**首次启动需联网下载约 90MB**（走下面的 HF 镜像），之后缓存在本机 `~/.cache/huggingface/hub/`，可离线运行。无网络且无缓存时 `app.py` 会启动失败。
- HF 镜像：`https://hf-mirror.com`（已在 `config.py` 里设为默认值）
