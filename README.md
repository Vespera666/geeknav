# 极客中转站 · GEEK NAV

一个单页的极客社区导航站：中文与国际的技术论坛、安全逆向社区、硬件创客站点，一处跳转。

纯静态，无依赖，无构建。手机加到桌面也能用。

## 文件

| 文件 | 作用 |
| --- | --- |
| `index.html` | 页面结构、样式、交互，全部内联 |
| `data.js` | **站点清单**，增删改只动这个文件 |
| `favicon.svg` | 图标 |
| `.nojekyll` | 让 GitHub Pages 跳过 Jekyll 处理 |

## 本地预览

直接双击 `index.html` 即可。或起个静态服务：

```bash
python -m http.server 8080
# 打开 http://localhost:8080
```

## 部署到 GitHub Pages

```bash
git init -b main
git add -A
git commit -m "init"
gh repo create geeknav --public --source=. --remote=origin --push
gh api -X POST repos/<你的用户名>/geeknav/pages \
  -f 'source[branch]=main' -f 'source[path]=/'
```

一两分钟后访问 `https://<你的用户名>.github.io/geeknav/`。

如果只想手动开：仓库 → Settings → Pages → Source 选 `main` / `root` → Save。

## 加一个站

编辑 `data.js`，往 `NAV_SITES` 里加一行：

```js
{ name: '站点名', host: 'example.com', url: 'https://example.com',
  cat: 'cn-general', lang: 'zh', pick: 1, tags: '关键词 用空格分隔',
  desc: '一句话说清它是干什么的、值不值得去。' }
```

- `cat` 取 `NAV_CATEGORIES` 里的 id
- `lang` 为 `zh` 或 `en`，只影响那个小角标
- `pick: 1` 表示重点推荐，会加一条琥珀色竖线

## 快捷键

| 键 | 作用 |
| --- | --- |
| `/` 或 `Ctrl/Cmd + K` | 聚焦搜索 |
| `Enter` | 打开第一个匹配结果 |
| `Esc` | 清空搜索 |
| `t` | 切换明暗主题 |

搜索会匹配站名、域名、描述和关键词。最近点过的站会记在本地，显示在顶部。
