# ⚖️ 法律咨询小程序 · Legal Consult Mini-Program

> **EN:** A self-hosted WeChat mini-program for plain-language legal Q&A that runs entirely on your own machine over LAN — no cloud services. A FastAPI backend pairs a local Ollama model (`qwen3.5:9b-legal`) with AnythingLLM vector retrieval and a local SQLite FTS5 statute database (1,207 laws / 52,116 articles), streaming answers with cited law articles. It also bundles a statute search, litigation-fee and limitation-period calculators, rule-based contract review, and legal-document drafting. AI output is **not legal advice** — please read the disclaimer below.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-FastAPI-009688.svg)](https://fastapi.tiangolo.com/)
[![Vue 3](https://img.shields.io/badge/Vue%203-uni--app-42b883.svg)](https://uniapp.dcloud.net.cn/)
[![SQLite FTS5](https://img.shields.io/badge/SQLite-FTS5-003b57.svg)](https://www.sqlite.org/fts5.html)
[![GitHub stars](https://img.shields.io/github/stars/takajie6223-cloud/legal-consult-miniprogram?style=social)](https://github.com/takajie6223-cloud/legal-consult-miniprogram)

**用大白话问劳动、租房、买卖、婚姻家庭问题，拿到带法条出处的回答——大模型、法条库、会话记录全部跑在你自己的电脑上，手机走局域网连过去，不依赖任何云服务。**

> ⚠️ **免责声明（请先读完再用）**
>
> 本项目所有咨询回答均由本地小模型按检索到的条文生成，**不构成法律意见**，可能有错漏甚至编造条文；诉讼费、诉讼时效两个计算器按公开通用规则（《诉讼费用交纳办法》《民法典》相关条款等）以纯 Python 代码计算，具体案件仍以法院受理标准和当地规定为准。合同审查与文书生成同样仅供参考，**正式使用前请找执业律师核对**。首次进入小程序时也有同样的确认弹窗，确认后才能开始咨询。
>
> 本项目定位为**自托管体验版**：个人主体自用与小范围试用，未取得企业主体与 AI 相关备案资质，**未上线微信正式版**。请勿将其作为对外提供法律服务的工具。

---

## 📖 目录

- [一分钟了解](#-一分钟了解)
- [它能做什么](#-它能做什么)
- [部署安装](#-部署安装)
- [技术栈与架构](#-技术栈与架构)
- [目录结构](#-目录结构)
- [隐私与数据](#-隐私与数据)
- [已知坑与开发者说明](#-已知坑与开发者说明)
- [路线图](#-路线图)
- [许可证](#-许可证)
- [支持与 Star](#-支持与-star)

---

## 🚀 一分钟了解

| | |
|---|---|
| **是什么** | 自托管的法律咨询微信小程序：大白话提问 → 带法条引用的流式回答，外加可独立使用的法条库与四个实用工具 |
| **跑在哪** | 你自己的电脑（局域网）。后端 FastAPI `:9100` + 本地 Ollama 模型 + AnythingLLM 向量检索 + SQLite 法条库；手机与电脑同一 Wi-Fi 即可真机预览 |
| **法条规模** | 本地 SQLite FTS5 全文库：**1,207 部法律法规 / 52,116 条现行条文**（含 333 部司法解释）；仓库内 `backend/corpus/laws/` 提供 413 个 Markdown 语料文件作为建库输入 |
| **核心亮点** | 回答逐条挂引用卡片可跳原文；诉讼费/时效计算每个数字可展开看依据；合同 20 条规则分级审查；文书模板生成；结果可存成长图分享 |
| **数据去向** | 全部留在本机：会话与法条库为本地 SQLite，`config.json` 已被 `.gitignore` 忽略，除你自己配置的 Ollama / AnythingLLM 端点外无任何外部上传 |
| **质量保障** | `tools/run_tests.py` 共 **141 条**后端验收测试，期望值由脚本独立复算后与真后端比对 |

**适合谁：** 想在自己机器上跑一个「能查条文、能算费用时效、能初筛合同」的个人法律工具的开发者；想学习 uni-app + FastAPI + 本地 RAG 全栈联调的同学；以及希望咨询数据不出家门的自用场景。

---

## ✨ 它能做什么

### 💬 大白话咨询，回答带出处

打开就是提问页：8 个领域（劳动、消费、租房、借贷、婚姻家庭等）× 每领域 3 条示例问题卡片，点一下就能问，也可以自己写。提问后答案**逐字流式**输出，答案下方挂着「依据 X 条法条 · X 条类案」的引用卡片——法条蓝标（带施行日期）、类案灰标，点法条卡片直达条文原文页。

回答结束后还会自动给出 **3 条「你可以接着问」**的追问建议，并生成一张按领域识别的**案情要素卡**：已从问句抽到的要素（如工作时长、金额、日期）打勾显示，缺失项排成输入框，补齐后点「带上补充再问一次」即可拼成结构化问句重新检索。

| 咨询首页 | 回答与法条引用 | 追问建议与案情要素 |
|:---:|:---:|:---:|
| <img src="docs/screenshots/01-home.png" width="260" alt="咨询首页"> | <img src="docs/screenshots/02-answer.png" width="260" alt="回答与法条引用"> | <img src="docs/screenshots/11-followups.png" width="260" alt="追问建议与案情要素"> |

### 📚 能搜、能翻的法条库

「法条」tab 是独立的条文库，支持三种查法：**关键词**（含口语→法条用词的同义词扩展，如「辞退→解除/解雇」「工资→劳动报酬」）、**条号**（如「第五百六十三条」）、**整部法**。不想搜也可以从 12 部常用法入口整部翻读。条文详情页会把目标条**前后各 5 条**一并列出看章节语境，并可「拿这条去咨询」直接跳回提问页。

| 法条库首页 | 法条搜索 | 法条详情（±5 条上下文） |
|:---:|:---:|:---:|
| <img src="docs/screenshots/03-laws.png" width="260" alt="法条库首页"> | <img src="docs/screenshots/04-laws-search.png" width="260" alt="法条搜索"> | <img src="docs/screenshots/05-lawdetail.png" width="260" alt="法条详情"> |

### 🧰 工具 tab：算钱、算时间、审合同、出文书

四个工具的算法全部写死在后端 Python 里（纯函数、毫秒级），模型只负责可选的「追问建议」与书面语润色，**算出的每个数字都能点开看是哪一条哪一段算的**。四个结果页底部都有「带这个结果去咨询」，点一下回到咨询页时输入框已填好结构化摘要加针对性问题（摘要原样可见、可改可删）；两个计算器页还能「保存分享图」，把结果画成 750px 宽竖版 PNG 存入相册。

| 工具总览 | 带结果去咨询 | 保存分享图 |
|:---:|:---:|:---:|
| <img src="docs/screenshots/10-tools.png" width="260" alt="工具 tab"> | <img src="docs/screenshots/12-ask-from-tool.png" width="260" alt="从工具结果带去咨询"> | <img src="docs/screenshots/13-share-card.png" width="260" alt="保存分享图按钮"> |

**1. 诉讼费计算器** — 按《诉讼费用交纳办法》第 13、14、15、16 条分段累算：财产案件九个档（1 万以下 50 元，1–10 万 2.5%，10–20 万 2% … 2000 万以上 0.5%），另算保全申请费（10 万以上 0.5%、封顶 5000 元）、执行申请费、支付令（受理费 1/3）、管辖权异议费；勾选「简易程序 / 调解 / 撤诉」自动减半。例如 10 万标的 → 2300 元，减半 1150 元。

**2. 诉讼时效计算器** — 普通 3 年、劳动仲裁 1 年、保险金 2 年、人寿 5 年、国际货物 4 年、最长保护期 20 年，也可自定天数/月数。届满日按《民法典》第 202 条「到期月的对应日」推算（2 月 29 日落到月末，节假日顺延会标注）；填中断日则从该日起重新计算，填中止事由消除日则取「满 6 个月」与原届满日的较晚者；到期前 90 天内变黄提示。

| 诉讼费计算器 | 诉讼时效计算器 |
|:---:|:---:|
| <img src="docs/screenshots/06-fee.png" width="300" alt="诉讼费计算器"> | <img src="docs/screenshots/09-limit.png" width="300" alt="诉讼时效计算器"> |

**3. 合同审查** — 20 条规则扫全文（试用期超上限、违约金过高、定金超 20%、押金写成定金、单方变更权、排除对方主要权利的格式条款、管辖约定不明、日息千分之五折算年化超 24% 等），按**高 / 中 / 低**风险排序，每条给出问题说明、修改建议与命中的条文原文位置；模型只额外写一段总体评价，不参与风险判定。正文可直接粘贴，也可从微信聊天选 `.txt` / `.docx` 文件（≤2 MB）自动抽取——服务端不落盘、不留副本。

**4. 文书生成** — 民事起诉状、劳动人事争议仲裁申请书、催告函三种。正文为固定格式模板加你填写的字段（此致、具状人、副本份数等位置严格按模板）；案由出现「劳动/工伤/辞退/工资」时会拒绝生成起诉状并引导去劳动仲裁。可选让模型把「事实与理由」润色成书面语，提示词明令不得添加你未提供的时间、金额、人名。

| 合同审查 | 合同上传文件抽取 | 文书生成 |
|:---:|:---:|:---:|
| <img src="docs/screenshots/07-contract.png" width="260" alt="合同审查"> | <img src="docs/screenshots/14-contract-upload.png" width="260" alt="合同上传文件抽取正文"> | <img src="docs/screenshots/08-document.png" width="260" alt="文书生成"> |

### 🗂️ 记录与反馈

「记录」tab 保存历史会话，可改名、删除、点开继续追问；回答支持点赞、点踩与复制。回答渲染为 markdown-lite 结构化排版（标题、列表、引用、加粗），引用卡片可展开原文并跳转法条详情。

> 上述截图由 `miniprogram/shot.html` 的示例数据驱动（虚构姓名/公司等示例数据），非真实咨询记录。

---

## 🛠️ 部署安装

### 前置条件

- **Python 3** 与 pip（后端）、**Node.js** 与 npm（前端构建）
- **微信开发者工具**（导入与预览小程序）
- **Ollama** 本机运行中，且备有模型 `qwen3.5:9b-legal`（默认地址 `http://127.0.0.1:11434`，可在 `config.json` 修改）
- **AnythingLLM** 本机运行中（默认 `:3001`），已建好工作区并取得 API Key（仅作类案向量检索）
- 真机预览：手机与电脑同一 Wi-Fi，并准备**你自己的**小程序 AppID（见下文真机一节）

> 说明：咨询问答依赖 Ollama + AnythingLLM 两路检索；诉讼费/时效/合同规则/文书模板为纯 Python 计算，仅「润色 / 总评 / 追问建议」会额外调用模型且带超时兜底。

### 第 1 步：克隆仓库

```bash
git clone https://github.com/takajie6223-cloud/legal-consult-miniprogram.git
cd legal-consult-miniprogram
```

### 第 2 步：后端环境与配置

```bash
cd backend
python -m venv .venv

# Windows
.venv\Scripts\pip install -r requirements.txt
# macOS / Linux
.venv/bin/pip install -r requirements.txt

cp config.example.json config.json
```

编辑 `backend/config.json`：

- `jwtSecret` **务必换成随机值**——示例里的固定值一旦用于生产等于没有鉴权（token 可被伪造）。生成方式：

  ```bash
  python -c "import secrets; print(secrets.token_urlsafe(32))"
  ```

- `allm.apiKey` / `allm.workspaceSlug`：填你的 AnythingLLM API Key 与工作区 slug；`ollamaBase` / `legalModel` 按你的 Ollama 实际地址与模型名调整。
- `wechat.appid` / `wechat.secret` 可以留空：留空时登录发 dev 游客 token，本机自用不受影响；两者都填才会真正调用 `jscode2session`。
- `config.json` 已在 `.gitignore` 中，不会被提交。

后端依赖（`backend/requirements.txt`）：`fastapi`、`uvicorn[standard]`、`httpx`、`PyJWT`、`pillow`（分享长图绘制）、`python-multipart`（合同文件上传）。

### 第 3 步：构建法条库 laws.db

本地 SQLite FTS5 法条库由导入脚本从语料重建（约 108 MB）：

```bash
cd backend
# Windows
.venv\Scripts\python.exe ../tools/import_laws.py
# macOS / Linux
.venv/bin/python ../tools/import_laws.py
```

- `import_laws.py` 解析「第X条」连续编号，生成 `backend/data/laws.db`，直接吃仓库内的 `backend/corpus/laws/` 语料即可。
- `tools/export_laws.py` 用于从本机 AnythingLLM 桌面版的文档存储抽语料到 `corpus/laws/`，依赖其本地存储路径；换机器跑不了时跳过它，直接用 `import_laws.py`。
- `backend/data/`（会话库 `law.db`、法条库 `laws.db`）均不进仓库，按本节自行生成。

法条检索实现要点：中文没有现成的 FTS 分词器，索引中存的是**重叠二元组**，短语查询等价于子串匹配；检索叠加口语→法条用词的同义词扩展与「核心法」先验排序，并刻意宁可返回 0 条也不硬凑——纯口语问题交给 AnythingLLM 的类案向量检索兜底。

### 第 4 步：启动后端

```bash
cd backend
# Windows
.venv\Scripts\python.exe -m uvicorn app.main:app --host 0.0.0.0 --port 9100
# macOS / Linux
.venv/bin/python -m uvicorn app.main:app --host 0.0.0.0 --port 9100

# 冒烟检查：应返回正常响应
curl http://127.0.0.1:9100/api/health
```

已验证链路：health ✓ dev 登录 ✓ 意图分流 ✓ RAG（法条 FTS + 类案向量并行检索 → Ollama 真流式生成）✓ 闲聊直连流式 ✓ 法条搜索/整部浏览/上下条上下文 ✓ 反馈/重命名 ✓。

### 第 5 步：编译并导入小程序

```bash
cd miniprogram
npm install
npm run build:mp-weixin   # 产物在 dist/build/mp-weixin
```

微信开发者工具 → 导入项目 → 选择 `miniprogram/dist/build/mp-weixin`；然后在 **详情 → 本地设置** 中勾选「**不校验合法域名**」（本地 HTTP 无证书，必勾）。

前端技术栈（`miniprogram/package.json`）：uni-app `3.0.0-5020620260917001`（Vue 3.4 + Vite 5.2），脚本 `build:mp-weixin` 即 `uni build -p mp-weixin`；另有 `dev:mp-weixin` 与 `dev:h5` 可用。

### 第 6 步：真机预览（手机与电脑同一 Wi-Fi）

已验证可用。先把**你自己的**小程序 AppID 填进 `miniprogram/src/manifest.json` 的 `mp-weixin.appid`（仓库里故意留空），并把 `miniprogram/src/utils/api.js` 的 `BASE_URL` 从 `http://127.0.0.1:9100` 改成**电脑当时的局域网 IP**（`ipconfig` 查看；`127.0.0.1` 在手机上指手机自己）。模拟器则保持 `127.0.0.1` 即可。

两个必须绕开的坑（细节见「已知坑」）：

1. **不能用「小程序测试号」的 AppID**：测试号能编译能跑模拟器，但预览/上传被开发者工具禁用，点「预览」会静默挂起后报 `handleUpload Timeout (code 10)`。判据：开发者工具本地存储中 `"isSandbox":true` 且 `appName` 显示为「xxx的小程序测试号」即为测试号；正式个人主体小程序（身份证 + 管理员手机号登记完成）为 `isSandbox:false` 且 `adminName` 非空。
2. **项目路径必须是纯 ASCII 的真实目录**，不能是 junction、也不能带中文：打包器解析不了指向中文目录的 junction，同样表现为上传阶段静默超时。构建后先镜像一份到 ASCII 目录再预览：

```bash
cd miniprogram && npm run build:mp-weixin
robocopy dist\build\mp-weixin D:\mp-preview /MIR   # 每次改完代码都要重新镜像；目标换成你机器上任一纯 ASCII 路径
cmd.exe /c 'cli.bat preview --project D:\mp-preview --qr-format image --qr-output D:\mp-preview\mp_preview.png'
```

`cli.bat` 位于开发者工具安装目录（Windows 默认 `C:\Program Files (x86)\Tencent\微信web开发者工具\`），需先在 设置 → 安全设置 打开服务端口；GUI 方式则是导入那个 ASCII 目录后点「预览」。约 30 秒出二维码，手机微信扫码后点右上角「···」→ **开发调试**（HTTP + 未备案域名必须开这个才允许发请求）→ 重新进入小程序。真机走逐字流式分支，与模拟器的整包返回不同（见已知坑第 1 条）。

后端端口需能被手机访问：Windows 可加一条入站规则放行 9100：

```bat
netsh advfirewall firewall add rule name="legal-mp-backend-9100" dir=in action=allow protocol=TCP localport=9100
```

### 部署验证清单

- [ ] `curl http://127.0.0.1:9100/api/health` 返回正常
- [ ] `backend/data/laws.db` 已生成，法条 tab 能搜到条文
- [ ] 开发者工具导入 `dist/build/mp-weixin` 且已勾「不校验合法域名」
- [ ] 模拟器提问约 10–20 秒后整段出答案（模拟器不走流式，属正常）；真机为逐字流式
- [ ] 四个工具页均可计算，且结果可「带去咨询」

---

## 🏗️ 技术栈与架构

### 技术栈

| 层 | 技术 | 说明 |
|---|---|---|
| 小程序前端 | uni-app（Vue 3.4）+ Vite 5.2 | 编译为微信小程序（`mp-weixin`），同时可跑 H5 预览 |
| 后端网关 | Python + FastAPI + Uvicorn | 登录、意图分流、SSE 流式、法条检索、会话/反馈、工具接口 |
| 本地模型 | Ollama `qwen3.5:9b-legal`（`:11434`） | 法律问答生成、追问建议、文书润色、合同总评 |
| 向量检索 | AnythingLLM（`:3001`，`mode=query`） | 相似案例（类案）检索，与法条 FTS 并行 |
| 法条库 | SQLite FTS5（`laws.db`） | 1,207 部 / 52,116 条；重叠二元组索引 + 同义词扩展 + 核心法先验 |
| 会话存储 | SQLite（`law.db`，WAL） | 用户、会话、消息、反馈 |
| 分享长图 | Pillow（后端绘制） | 750px 宽竖版 PNG，后端按同一规则复算，字节确定性一致 |
| 合同解析 | 标准库 `zipfile` | 解 `word/document.xml`，不引入 python-docx |

### 一次提问在机器里走了哪条路

```
小程序 (uni-app Vue3 → 微信开发者工具)
   │  http://本机IP:9100
   ▼
backend/  FastAPI 网关（登录、意图分流、SSE 流式、法条检索、会话与反馈、工具接口，SQLite 存储）
   ├─ 法律问题 → ① 本地 laws.db 全文检索（FTS5，找法条）
   │             ② AnythingLLM :3001 mode=query（找相似案例）— 两路并行
   │          → Ollama qwen3.5:9b-legal :11434 生成，逐字推给前端
   ├─ 闲聊     → 直连 Ollama，不检索
   └─ /api/fee /limit /contract /document → 纯 Python 算法 + laws.db 取依据
                              （只有「润色 / 总评 / 追问建议」会额外调一次模型，且带超时兜底）
```

### 工具接口一览（均需登录态，位于 `backend/app/routers/tools.py`）

| 接口 | 用途 |
|---|---|
| `GET /api/fee/meta` · `POST /api/fee` | 诉讼费计算器元数据与计算 |
| `GET /api/limit/meta` · `POST /api/limit` | 诉讼时效计算器元数据与计算 |
| `POST /api/contract/review` | 合同审查（20 条规则） |
| `POST /api/contract/extract` | 上传 `.txt` / `.docx` 抽取正文（≤2 MB，不落盘） |
| `GET /api/document/spec` · `POST /api/document/generate` | 文书字段规格下发与生成（前端不写死字段表） |
| `POST /api/followups` · `POST /api/elements` | 追问建议与案情要素抽取 |
| `POST /api/share/fee` · `POST /api/share/limit` | 分享长图（直接返回 `image/png`） |

分享长图的金额与日期由后端按同一套规则再算一遍，前端传来的数字进不了图；同一份输入两次生成的字节完全一致。字体使用系统微软雅黑/黑体。

合同文件抽取细节：`.docx` 用标准库 `zipfile` 解 `word/document.xml`（Word 把一句话拆成多个 run 也能拼回整句）；`.txt` 依次尝试 UTF-8 / GBK / Big5；超 2 万字按输入框上限截断并说明；解出的正文原样填回输入框可继续手改，之后走同一条审查链路。`.doc` / `.pdf` / `.wps` 会被明确拒绝并提示另存格式。

---

## 📁 目录结构

```
legal-consult-miniprogram/
├── backend/                 FastAPI 网关（登录、意图分流、SSE 对话、法条检索、会话/反馈、工具接口）
│   ├── app/
│   │   ├── routers/         auth（登录）/ chat（对话）/ laws（法条）/ tools（工具接口）
│   │   └── services/        lawsearch(FTS5) / feecalc(诉讼费) / limcalc(时效) / contract(20 条审查规则)
│   │                        document(文书模板) / elements(案情要素) / followup(追问建议)
│   │                        sharecard(分享长图) / docparse(合同文件抽取) / intent(意图分流) 等
│   ├── corpus/laws/         法条全文语料（Markdown，413 个文件，import 脚本输入）
│   ├── config.example.json  配置模板（复制为 config.json 后填写，config.json 不入库）
│   └── requirements.txt     后端依赖
├── miniprogram/             uni-app Vue3 源码（产物在 dist/build/mp-weixin）
│   └── src/pages/           咨询 / 法条 / 工具 / 记录 四个 tab + 法条详情、诉讼费、时效、合同、文书、免责声明页
├── tools/                   语料导出 / 法条库导入 / 验收测试 / 报告渲染 / 截图抓取 / 后端重启
└── docs/                    效果图（screenshots/）、验收测试报告（HTML/PDF/JSON）
```

`backend/data/`（`law.db` 会话库、`laws.db` 法条库）与 `backend/config.json` 均不进仓库，按部署一节自行生成。

---

## 🔐 隐私与数据

- **数据全在你自己的机器上**：会话记录写入 `backend/data/law.db`（SQLite，已被 `.gitignore` 忽略），法条库 `laws.db` 由 `tools/import_laws.py` 从公开法条原文重建；除你配置的 Ollama / AnythingLLM 端点外，没有任何外部上传。
- **合同文件不落盘**：上传的 `.txt` / `.docx` 解析后仅以字符串形式返回前端回填输入框，服务端不保存副本。
- **密钥不入库**：`backend/config.json`（含 `jwtSecret`、AnythingLLM Key、微信凭据）已在 `.gitignore` 中；请务必把 `jwtSecret` 换成随机值后再使用。
- **语料为公开法规原文**：`backend/corpus/laws/` 是公开发布的法律法规与司法解释原文，不含个人信息；效果图全部由 `miniprogram/shot.html` 写死的示例数据（虚构姓名/公司等）驱动，不是真实咨询。注意：「记录」页截图会带你自己的真实咨询标题，请勿提交此类截图。

---

## 🧪 已知坑与开发者说明

以下均为实际踩过的坑，部署或二次开发前建议通读。

1. **开发者工具模拟器不走流式**。stable 2.02 对 `enableChunked` 的 POST 会在网络层完成请求（后端 200、答案已存库）却一个回调都不给 JS。`chatStream` 用 `uni.getDeviceInfo().platform === "devtools"` 识别模拟器，直接改调 `POST /api/chat_once`，所以**模拟器里提问 10–20 秒后整段出答案、没有逐字效果是正常表现**。
2. **真机的 chunk 回调参数形态不唯一**。安卓实测给的是 `chunk.data`，而非文档常见的 `chunk.message.data`；取错字段的表现是「请求成功、答案已入库，界面上却是一个空白气泡」。`chunkData()` 已按 `data` / `message.data` / 裸 buffer 三种形态兜底，`success` 里只要一个事件都没解出来就一律转 `chat_once`，不会再出白块。
3. **模拟器里回答空白不代表后端失败**——后端可能已正常生成并存进 `data/law.db`，先查库再查前端。
4. **冷启动第一条消息慢**（Ollama 卸载后加载模型约 10–20s），后续首字约 7s；可用 `OLLAMA_KEEP_ALIVE` 缓解。
5. **语音输入在个人主体小程序不可用**：微信同声传译插件在个人主体后台搜不到、加不了，前端按钮已用 `VOICE_ENABLED=false` 关掉，代码保留。
6. **「保存分享图」是后端 Pillow 画的**，不是小程序 canvas——模拟器画不出也验不了。存相册依赖 `scope.writePhotosAlbum` 授权，被拒后 `saveImageToPhotosAlbum` 的 fail 里含 `deny/auth`，前端提示去右上角设置里放开；这一步只在真机上验得成。
7. **旧 token 会让所有接口 401**：换过 `config.json` 的 `jwtSecret`（或 token 满 30 天过期）后，storage 里的旧 token 会让所有接口返回 401，而 `ensureLogin()` 只看「有没有 token」，不清掉就永远登不回来。四个出口（普通请求、分享图 arraybuffer、`uploadFile`、`chat_once` 整包）都带自愈：遇 401 清 token → 静默重登（并发请求合并成一次）→ 原请求重放一次，只重放一次不会递归。
8. **`tools/render_report.py` 打印 PDF 时会另开一个临时 Chrome profile**：只要机器上有别的 Chrome 在跑（截图脚本、日常浏览器），共用默认 profile 会让 headless 直接退出、一个字节都不写，旧版还会用「文件存在且够大」误报成功。现在改成比对目标文件 mtime，写不进去就明确失败退出（比如那份 PDF 正被查看器开着）。
9. **开发者工具的 `proxyType` 建议保持 `DIRECT`**（模拟器直连，不走系统代理），否则本机 9100 的请求可能被代理截掉。
10. **真机预览的两个大坑**：测试号 AppID 与非 ASCII/中文/junction 路径都会导致上传阶段静默超时，判据与解法见部署第 6 步。

### 环境回归自测（141 条验收测试）

```bash
cd backend && .venv/Scripts/python.exe ../tools/run_tests.py
# 141 条：接口组按功能分组累积写 docs/report/results.json
# 覆盖诉讼费档位/减半/保全封顶、时效对应日与中断中止、分享长图（尺寸/体积/确定性/鉴权）、
# 合同 20 规则、文书三种模板、要素抽取、追问建议、chat_once、法条检索

cd backend && .venv/Scripts/python.exe ../tools/run_tests.py --only mp     # 小程序收流 6 形态 + 带去咨询摘要 + 401 自愈
cd backend && .venv/Scripts/python.exe ../tools/run_tests.py --only build  # dist 产物检查（按钮、接口、全局样式在不在包里）
cd miniprogram && node test_ask.mjs       # 带去咨询摘要：空项过滤、长度截断、跳转目标
cd miniprogram && node test_relogin.mjs   # 401 自愈：stub uni 跑 src/utils/api.js，12 条断言
cd backend && .venv/Scripts/python.exe ../tools/render_report.py --pdf  # results.json → index.html + 验收测试报告.pdf
```

流式收流的看门狗用例（需先 `npm run build:mp-weixin`，用例读 dist 真实产物）：

```bash
cd miniprogram && npm run build:mp-weixin
node test_watchdog.mjs                                        # 模拟器：0 次流式请求、1 次 chat_once
PLATFORM=android SWALLOW=0 node test_watchdog.mjs             # 真机逐块流式
PLATFORM=android SWALLOW=0 SHAPE=data node test_watchdog.mjs  # 安卓 chunk.data 形态
PLATFORM=android SWALLOW=0 SHAPE=raw node test_watchdog.mjs   # 回调直接给 buffer
PLATFORM=android SWALLOW=0 EMPTYSTR=1 node test_watchdog.mjs  # 无可用 chunk + 空 body → 转 chat_once
PLATFORM=android SWALLOW=1 node test_watchdog.mjs             # 真机无回调 → 25s 看门狗
```

`tools/test_p1.py` 是 P1 时期的 65 条老脚本，已被 `run_tests.py` 的分组跑批取代，留作参照。`touristappid` 下驱动不了模拟器界面（`cli.bat auto` 能起，但 `App.getCurrentPage` 一律超时），UI 层验证靠上述 Node 用例代跑 + 真机扫码。

### 效果图如何重新生成

效果图由无头 Chrome 抓 H5 产物得到：

```bash
cd miniprogram && npx uni --host 127.0.0.1   # H5 dev server，默认 5173；后端 9100 也要在跑
node ../tools/shot.mjs "http://127.0.0.1:5173/shot.html?page=/pages/laws/laws&act=laws&q=试用期" ../docs/screenshots/04-laws-search.png
```

`miniprogram/shot.html` 在同源 iframe 里加载指定页面并按 `act` 参数把界面点到目标状态（`ask&cell=N` 提问并展开引用 / `askq&q=…` 自定义长句提问演示追问与要素，配 `scroll=end` 滚到底 / `laws&q=…` 搜法条 / `browse&law=N` 整部浏览 / `fee&amount=100000` 算诉讼费并展开明细 / `contract` 贴示例合同出风险清单 / `document` 填示例表单出起诉状（加 `&then=ask` 可继续点「就这份文书去咨询」）/ `askbtn` 把「带这个结果去咨询」按钮滚进视口 / `upload` 在合同页伪造文件选择走完上传抽取回填 / `wait&sel=…&hold=ms` 静态页），置 `title=READY` 后 `tools/shot.mjs` 通过 CDP 截图，`--force-device-scale-factor=2` 出 750 宽高清图（第 4、5 个参数可改视口高宽）。

---

## 🗺️ 路线图

- **正式发布（未做）**：补 `backend/config.json` 的 `wechat.appid/secret`（现在故意留空，登录走 dev 游客 token）、服务类目、AI 相关声明与企业主体/AI 备案资质后，才谈得上正式上线。
- **已完成（P2 三项）**：计算器结果分享成长图、工具结果带去咨询、合同审查上传 txt/docx（`wx.chooseMessageFile` + 标准库 zipfile，不做 OCR）。
- **下一步候选**：
  - 口语问句的法条召回再稳一点（纯口语问题目前容易 0 命中，靠 AnythingLLM 类案兜底）；
  - `lawsearch` 的「核心法」先验排序：刑诉规则这类程序法不该压过民法典常用条；
  - 回答里偶发的 `[5][7]` 裸标记（引用号超出实际返回条数时前端没吃掉）；
  - 语料里 `422_…调解仲裁法.md` 的文件名与实际法名不一致，导入时按标题校正。

---

## 📄 许可证

代码以 **MIT** 许可发布，见 [LICENSE](LICENSE)。

`backend/corpus/laws/` 中的法律法规与司法解释原文，按《著作权法》第五条不属于著作权保护对象；官方发布渠道的转载要求请自行核对。

---

## ⭐ 支持与 Star

如果这个项目对你有帮助，欢迎点个 **Star** ⭐，让更多想自托管法律工具的人看到它。

- 遇到部署问题、发现计算口径与现行规定不符、或有功能建议，请通过 **GitHub Issues** 反馈（这是本项目唯一的联系渠道）。
- 提 Issue 时建议附上：后端日志片段、请求接口与参数、期望结果与实际结果；涉及法条口径的请注明法规名称与条号，便于核对。
- 请勿在 Issue 中粘贴真实个人案件信息、真实合同全文或任何密钥。

---

<sub>法律咨询小程序 · 自托管体验版 · by takajie6223-cloud (Jason) · 本项目不构成法律意见，正式使用前请咨询执业律师。</sub>
