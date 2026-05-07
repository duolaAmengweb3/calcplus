# Deploy `web/` to GitHub Pages

App Store 审核必须能打开 Privacy / Terms / Licenses 三个页面。否则会被拒。

## 一次性配置

1. 创建一个公开仓库：例如 `https://github.com/duolaameng/calcplus`
2. 把整个 `calculator/web/` 目录推到仓库的 `main` 分支根目录（或 `docs/` 下）
   ```bash
   cd /Users/duolaameng/Desktop/applestore/calculator/web
   git init
   git add .
   git commit -m "init: privacy/terms/licenses"
   git branch -M main
   git remote add origin git@github.com:duolaameng/calcplus.git
   git push -u origin main
   ```
3. 仓库 Settings → Pages → Source = `main` branch / root → Save
4. 等 1-2 分钟后访问：
   - https://duolaameng.github.io/calcplus/index.html
   - https://duolaameng.github.io/calcplus/privacy.html
   - https://duolaameng.github.io/calcplus/terms.html
   - https://duolaameng.github.io/calcplus/licenses.html

## 验证

```bash
for p in index privacy terms licenses; do
  echo -n "$p: "
  curl -s -o /dev/null -w "%{http_code}\n" "https://duolaameng.github.io/calcplus/$p.html"
done
```

四个都得是 200。

## 内容更新流程

改完 HTML → `git commit` → `git push` → 等 30 秒 GitHub Pages 自动重发布。
