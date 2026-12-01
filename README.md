# 个人工作台

一个纯静态的本地工作台：26 个入口卡片 + 欠款台账 + 考勤/课程日历。无后端、无数据库、无 npm 依赖，双击 HTML 就能用。

## 快速开始

**方式一（最简单）**：双击 `index.html`。

**方式二（推荐，字体与样式加载更稳）**：随便起一个静态服务器指向本目录。

```bash
python -m http.server 8000
# 或
npx serve .
```

浏览器打开 `http://127.0.0.1:8000`。

## 三个页面

| 文件 | 内容 |
|---|---|
| `index.html` | 工作台首页：26 个入口卡片、10 个分类 Tab、卡片增删改、两套配色切换 |
| `debt.html` | 人情往来 / 公司欠款台账：三级结构（分类 → 月份 → 每笔收支）、日历流水、勾选结清 |
| `work.html` | 考勤与课程双日历：加班 / 调休按 0.5h 步进，跨天课程自动连成长条 |

页面之间互相跳转，**三个 HTML 必须放在同一目录**，改名会断链。

## 目录结构

```
.
├── index.html            # 首页
├── debt.html             # 欠款台账
├── work.html             # 考勤与课程
└── assets/
    ├── tailwind.css      # Tailwind 按本页用到的类编译出的静态样式（约 14 KB gzip）
    ├── fonts.css         # 字体声明
    └── fonts/            # Noto Sans SC / Noto Serif SC 子集（woff2，共约 1.2 MB）
```

## 完全离线

外部依赖已全部本地化，**运行时不请求任何外部域名**：

- Tailwind 原本走 `cdn.tailwindcss.com` 的运行时编译，现已用 Tailwind CLI 预编译成 `assets/tailwind.css`，只保留页面实际用到的类；
- Google Fonts 原本走 `fonts.googleapis.com`，现已提取页面全部用字（675 个字符）做成 woff2 子集，存放在 `assets/fonts/`。

内网、断网、离线 U 盘拷贝，样式和字体都不会退化。

> 字体子集只覆盖当前页面出现的字。之后自己新增卡片、写进了新汉字，这些字会回退到系统字体（PingFang SC / 微软雅黑）。如果想要完整字库，把 `assets/fonts.css` 换回 Google Fonts 的完整 CSS 即可。

## 数据存在哪

全部在浏览器 `localStorage`，服务端不保存任何东西。

| key | 内容 |
|---|---|
| `wb.cards.v1` | 卡片的改名 / 隐藏 / 新增 |
| `wb.theme.v1` | 配色主题（`warm` 暖米 / `rose` 紫粉） |
| `debtBook.v4` | 欠款台账（个人借款 + 公司欠款） |
| `debtBook.v1` | 首页欠款卡读取的精简数据 |
| `work.cal` | 考勤记录与课程 |

意味着：换浏览器、换设备、清缓存都会丢数据；同一台机器上三个页面共享同一份数据。要跨设备同步得自己加后端。

首次打开会写入一份**示例数据**，可以直接改成自己的，也可以点界面上的清空按钮重来。

## 浏览器要求

Chrome / Edge 111+、Safari 16.4+。

页面用了 CSS `:has()` 和 `color-mix()`，低于这些版本会出现卡片布局错乱。

## 部署

任意静态服务器指向本目录，默认入口 `index.html`，不需要 PHP / Node / 数据库 / rewrite 规则。

- **NAS（Web Station 等）**：新建网站，根目录指向本文件夹
- **nginx**：`root /path/to/this/folder;` + `index index.html;`
- **GitHub Pages**：仓库 Settings → Pages → Branch 选 `main`、目录选 `/ (root)`

## 许可

MIT
