# 极客中转站 · GEEK NAV

**线上地址：<https://vespera666.github.io/geeknav/>**

51 个极客社区的单页导航：中文与国际的技术论坛、安全逆向社区、硬件创客站点，一处跳转。

纯静态，零依赖，无构建。手机加到桌面就是一个 App。

## 文件

| 文件 | 作用 |
| --- | --- |
| `index.html` | 结构、样式、交互，全部内联 |
| `data.js` | **站点清单**，增删改只动这个文件 |
| `favicon.svg` | 图标 |
| `.nojekyll` | 让 GitHub Pages 跳过 Jekyll |

## 加一个站

编辑 `data.js`，往 `NAV_SITES` 里加一行：

```js
{ name: '站点名', host: 'example.com', url: 'https://example.com',
  cat: 'cn-general', lang: 'zh', pick: 1, tags: '关键词 用空格分隔',
  desc: '一句话说清它是干什么的、值不值得去。' }
```

- `cat` 取 `NAV_CATEGORIES` 里的 id（`cn-general` / `cn-sec` / `cn-hw` / `intl` / `intl-sec` / `intl-hw` / `qa`）
- `lang` 为 `zh` 或 `en`，只影响那个小角标
- `pick: 1` 表示重点推荐，卡片左侧会有一条琥珀色竖线
- `tags` 只参与搜索，不显示

## 改完怎么上线

**最快**：在 GitHub 网页上直接编辑 `data.js`（文件页右上角铅笔 → Commit changes），Pages 会自动重建，一两分钟生效。

**本地有仓库时**：

```bash
git clone https://github.com/Vespera666/geeknav.git
cd geeknav
# 改 data.js
git commit -am "add: 某某社区"
git push
```

## 本地预览

双击 `index.html` 就能用。或起静态服务：

```bash
python -m http.server 8080
# http://localhost:8080
```

## 快捷键

| 键 | 作用 |
| --- | --- |
| `/` 或 `Ctrl/Cmd + K` | 聚焦搜索 |
| `Enter` | 打开第一个匹配结果 |
| `Esc` | 清空搜索 |
| `t` | 切换明暗主题 |

搜索匹配站名、域名、描述和关键词，可用空格叠加多个条件。点过的站会记在本地，显示在顶部「最近」。

## 说明

- 无追踪、无统计、无外部字体，所有状态只存 `localStorage`
- 主题默认跟随系统，手动切换后会记住
- 站点均为公开社区，描述为主观备注，不保证持续可用
