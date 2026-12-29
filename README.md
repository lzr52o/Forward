# Forward Hub (Cloudflare Workers + KV + D1)

一个完全免费、无需 R2、可直接部署到 Cloudflare 的 Forward 模块托管服务。

支持：
- 上传 Forward 模块（≤5MB）
- 自动存储到 KV
- 自动写入 D1 数据库
- 列出所有模块
- 获取模块内容
- 删除模块
- 自动生成订阅链接

---

## 🚀 部署步骤

### 1. Fork 或 Clone 本仓库


### 2. 进入 Cloudflare Dashboard → Workers & Pages → Create

选择：

- **Deploy from GitHub**
- 选择你的仓库 `forward-widget`

Cloudflare 会自动识别 `wrangler.toml` 并部署。

---

## 📦 API 说明

### 上传模块（POST）


FormData:

| 字段 | 类型 | 说明 |
|------|------|------|
| file | File | 模块文件（≤5MB） |

---

### 获取模块列表


---

### 获取模块内容


---

### 删除模块


---

## 📌 订阅链接格式


可直接用于 Forward App。

---

## 🛠 技术栈

- Cloudflare Workers
- KV 存储
- D1 数据库
- 原生 JavaScript（无依赖）

---

## 🧩 数据库结构（自动创建）


---

## ❤️ 作者

仓库维护者：lzr52o  
用途：Forward 模块托管服务

---

## 🙏 致谢与协议（署名）

- Forward Hub 托管服务代码（`src/`、`public/`）：© 2026 lzr52o，保留所有权利。
- `widgets/` 与 `echo.fwd`、`nsfw.fwd` 等订阅中的模块均为上游作者作品，版权归原作者所有，本仓仅作收集整理；上游均未发布开源协议文件，仅供个人订阅使用，禁止商用。

| 头像 | 作者 | 说明 | 协议 |
|---|---|---|---|
| <img src="https://github.com/MakkaPakka518.png?size=64" width="32" height="32" alt="MakkaPakka518"> | [MakkaPakka](https://github.com/MakkaPakka518) | echo 观影模块 22 个（原作，合集整理署名 Echo）、91Porn/MissAV/Jable 合著 | 无开源协议 |
| — | EL | 123AV、Beeg、FYPTT、KBJFan、PUBJAV、套路SM、Tik.Porn、WOW.4K、XXXFollow、YesPorn、JavPlayer 等 | 无开源协议，GitHub 账号未核实 |
| — | AiKuai / 宝宝巴士 / GM / 廿二日 / Ti / Speedo / 海带 / CC / Eric / 墨白 / nibiru | 各自模块见模块文件内署名 | 无开源协议，GitHub 账号未核实 |
| — | InchStudio | Stripchat 模块引用 [InchStudio/ForwardWidgets](https://github.com/InchStudio/ForwardWidgets) | 未核实 |

- 第三方库：91Porn、XVideos 模块内嵌 [lodash](https://github.com/lodash/lodash)（MIT 协议，Copyright JS Foundation and other contributors），按 MIT 条款保留此声明。
- `icon.png` 出处未核实，如有侵权请联系删除。
