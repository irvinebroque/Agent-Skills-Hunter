# Daily News Website Template

终端风格的日报网站模板，用于将 Markdown 日报转换为静态 HTML 网站。

## 特点

- **终端风格设计** - 黑色 header + 白色内容区
- **JetBrains Mono 字体** - 等宽字体显示代码/日期
- **响应式布局** - 适配手机和桌面
- **日期导航** - 快速切换历史日报
- **星级分组** - 五星/四星/值得一看

## 使用方法

### 1. 初始化网站

将模板复制到 `website/` 后，在包含 `output/` 日报的工作目录下执行：

```bash
python3 website/build.py
```

### 2. 部署到 Cloudflare Workers（推荐）

Cloudflare Workers 原生支持[静态资产托管](https://developers.cloudflare.com/workers/static-assets/)，可通过 [`cf` CLI](https://developers.cloudflare.com/cf/) 自动配置并部署：

#### 方式 A：使用 `cf` CLI（自动配置）

1. 安装并登录 `cf` CLI（请使用受支持的 Node.js LTS 版本的最新补丁版）：

```bash
npm install --global cf@latest
cf auth login
```

2. 在已执行 `python3 build.py` 生成 `dist/` 的目录中运行 `cf init .`，自动检测静态输出目录并生成 [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/) 等配置文件，然后本地预览并部署：

```bash
cd website
cf init .      # 自动检测 dist/ 并生成配置
cf dev         # 本地预览
cf deploy      # 部署到 Cloudflare Workers
```

如需自定义 Worker 名称、域名（`worker.domains`）或静态资产行为，可直接编辑生成的 `cloudflare.config.ts`。

如果不想在目录中添加配置文件，也可以在构建完成后直接部署静态目录：

```bash
cf deploy ./dist
```

#### 方式 B：连接 Git 自动部署（Workers Builds）

```bash
cd website
git init
git add -A
git commit -m "Initial commit"
gh repo create daily-news-web --public --source=. --push
```

然后在 Cloudflare 控制台 **Workers & Pages** → **Create application** 连接 GitHub 仓库（详见 [Workers Builds 文档](https://developers.cloudflare.com/workers/ci-cd/builds/)）：
- Build command: 留空。仓库只包含 `website/`，需要先在本地运行 `python3 build.py` 并提交 `dist/`。
- Deploy command: `npx cf deploy`（已提交 `cf init .` 生成的配置）或 `npx cf@latest deploy ./dist`

### 3. 部署到 Cloudflare Pages

```bash
cd website
git init
git add -A
git commit -m "Initial commit"
gh repo create daily-news-web --public --source=. --push
```

然后在 Cloudflare Pages 控制台：
- Build command: `python3 build.py`
- Build output: `dist`

### 4. 每日更新

生成新日报后，使用 `cf` CLI 直接部署到 Cloudflare Workers：

```bash
cd website
python3 build.py
cf deploy                           # 或 cf deploy ./dist
```

如使用 Git 自动部署：

```bash
cd website
python3 build.py
git add -A
git commit -m "Add report for $(date +%Y-%m-%d)"
git push origin main
```

Cloudflare Workers（Workers Builds）或 Cloudflare Pages 会自动重新部署。

## 文件结构

```
website/
├── build.py          # 构建脚本
├── dist/             # 生成的静态网站
│   ├── index.html    # 首页（最新日报）
│   └── YYYY-MM-DD.html
└── README.md         # 本文件
```

## 自定义

修改 `build.py` 中的样式变量：

```python
:root {{
    --bg-primary: #fafafa;    # 主背景色
    --bg-terminal: #1a1a1a;   # 终端 header 背景
    --accent: #2563eb;        # 主题蓝色
    --star: #f59e0b;          # 星级颜色
}}
```

## 依赖

- Python 3.8+（无第三方依赖，用于生成静态 HTML）
- 受支持的 Node.js LTS 版本的最新补丁版与 [`cf` CLI](https://developers.cloudflare.com/cf/)（使用 CLI 部署到 Cloudflare Workers 时需要）

## 自动部署

可与 GitHub Actions 配合，实现自动构建并部署。

### 部署到 Cloudflare Workers（推荐）

在仓库 Secrets 中配置 `CLOUDFLARE_API_TOKEN` 和 `CLOUDFLARE_ACCOUNT_ID`（详见 [`cf` CI 文档](https://developers.cloudflare.com/cf/ci/)）：

```yaml
name: Deploy to Cloudflare Workers
on:
  push:
    branches: [main]
  schedule:
    - cron: '0 2 * * *'  # 每天 10:00 (北京时间)

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
      # 使用本地构建并提交的 dist/。若已提交 package.json 和 package-lock.json，可先运行 npm ci 再执行 npx cf deploy ./dist。
      - run: npx --yes cf@latest deploy ./dist
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

### 部署到 GitHub Pages

```yaml
name: Build and Deploy
on:
  push:
    branches: [main]
  schedule:
    - cron: '0 2 * * *'  # 每天 10:00 (北京时间)

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: python3 build.py
      - uses: actions/deploy-pages@v4
```
