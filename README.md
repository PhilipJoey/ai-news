# 📰 每日 AI 新闻 · 给普通人看

一个零成本、公网可访问的 AI 新闻网站。每天自动抓取四个方向的最新 AI 新闻并展示:

- 🤖 AI 热点
- 🔬 AI + 物理 / 科学
- 📈 AI + 股票 / 金融
- 🎮 AI + 游戏

## 它是怎么工作的

```
GitHub Actions(每天定时)→ 运行 scripts/fetch_news.py
   → 从 Google News 抓新闻 → 生成 data/news.json → 自动提交
GitHub Pages → 把 index.html 发布到公网,网页读取 news.json 展示
```

没有服务器、没有数据库、不花钱。所有抓取都在 GitHub 的服务器上完成。

---

## 部署步骤(约 5 分钟)

### 1. 上传到 GitHub
1. 注册 / 登录 [github.com](https://github.com)。
2. 点右上角 **+ → New repository**,仓库名随意(例如 `ai-news`),选 **Public**,点 **Create**。
3. 在新仓库页面点 **uploading an existing file**,把本文件夹里的所有内容拖进去(包括隐藏的 `.github` 文件夹),提交。
   - 如果你会用 git,也可以直接 `git push`。

### 2. 开启 GitHub Pages
1. 进入仓库的 **Settings → Pages**。
2. **Source** 选 **Deploy from a branch**,分支选 `main`,文件夹选 `/ (root)`,**Save**。
3. 等一两分钟,页面顶部会出现你的网址,形如:
   `https://你的用户名.github.io/ai-news/`
   这就是公网可以打开的地址。

### 3. 让新闻自动更新
1. 进入仓库 **Settings → Actions → General**,把 **Workflow permissions** 设为 **Read and write permissions**,保存。(让脚本能把更新提交回来)
2. 进入 **Actions** 标签页,选左侧 **Update AI News**,点 **Run workflow** 手动跑一次。
3. 跑完后 `data/news.json` 会被真实新闻替换,刷新网页即可看到。
4. 之后每天 **北京时间早上 6 点** 自动更新,无需任何操作。

---

## 想自己调整?

打开 `scripts/fetch_news.py` 顶部的「配置区」:

- **改语言**:把 `LANG, COUNTRY, CEID` 改成 `"en-US", "US", "US:en"` 就看英文新闻。
- **加方向 / 改关键词**:编辑 `TOPICS` 列表,每个方向是一组搜索词(用 `OR` 连接)。
- **每个方向取多少条**:改 `MAX_PER_TOPIC`。

改完提交,下次自动运行就生效;想立刻看效果就去 Actions 手动 Run 一次。

## 改更新时间

编辑 `.github/workflows/update-news.yml` 里的 `cron`。注意用的是 UTC 时间,北京时间需 −8 小时。
例:想每天北京时间中午 12 点更新 → UTC 04:00 → `cron: "0 4 * * *"`。

## 本地预览(可选)

```bash
cd "AI News"
python scripts/fetch_news.py     # 抓一次真实新闻(需要联网)
python -m http.server 8000       # 浏览器打开 http://localhost:8000
```
