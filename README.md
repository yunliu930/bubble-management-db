# Bubble Mechanism Database · 使用说明

电解水气泡管理机制图库。每条记录 = 一张机制示意图 + 一组结构化元数据，可按关键词、类别、年份检索与筛选。

## 目录结构

```
bubble-mechanism-db/
├─ index.html          # 单文件应用（含内联数据，可直接双击打开）
├─ data/
│  └─ entries.json     # 数据源（权威版本，改这个）
└─ images/
   ├─ BM-041.png
   └─ BM-042.png
```

## 本地查看

**方式一：直接双击 `index.html`**（最简单，已内联数据，无需服务器）

**方式二：起本地服务器**（推荐，改完 JSON 立刻生效）

```powershell
cd "$env:USERPROFILE\Desktop\bubble-mechanism-db"
python -m http.server 8000
# 浏览器打开 http://127.0.0.1:8000
```

## 新增一条记录

1. 把图片放进 `images/`，文件名严格用编号：`BM-043.png`
2. 在 `data/entries.json` 的 `entries` 数组里加一项（复制现有条目改字段即可）
3. 若双击方式查看，需重新把 JSON 内联进 `index.html`（见下方脚本）

### 字段说明

| 字段 | 必填 | 说明 |
|---|---|---|
| `id` | 是 | 唯一主键，如 `BM-043`，与图片文件名一致 |
| `title` | 是 | 图中主标题 |
| `image` | 是 | 相对路径 `images/BM-043.png` |
| `journal` | 是 | 期刊名 |
| `year` | 是 | 年份（数字） |
| `doi` | 否 | 不带 `https://doi.org/` 前缀 |
| `category` | 是 | 必须是 `categories` 里已有的 id |
| `tags` | 是 | 中英双语数组，检索会匹配 |
| `principle` | 是 | 图中"功能原理"栏原文 |
| `scope` | 是 | 图中"适用范围"栏原文 |
| `verified_in_electrolysis` | 是 | `true` / `false`，是否在真实电解环境验证过 |
| `status` | 否 | `published` / `draft` |

## 内联数据同步脚本

改完 `data/entries.json` 后运行，把数据写回 `index.html`，保证双击打开时也是最新内容：

```powershell
$proj = "$env:USERPROFILE\Desktop\bubble-mechanism-db"
$json = Get-Content "$proj\data\entries.json" -Raw -Encoding UTF8
$html = Get-Content "$proj\index.html" -Raw -Encoding UTF8
$html = [regex]::Replace($html,
  '(?s)(<script type="application/json" id="dataScript">).*?(</script>)',
  { param($m) $m.Groups[1].Value + "`r`n" + $json + "`r`n" + $m.Groups[2].Value })
[IO.File]::WriteAllText("$proj\index.html", $html, (New-Object Text.UTF8Encoding($false)))
Write-Output "已同步"
```

## 发布到 GitHub Pages

```powershell
cd "$env:USERPROFILE\Desktop\bubble-mechanism-db"
git init
git add .
git commit -m "init: bubble mechanism database"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

然后在 GitHub 仓库 **Settings → Pages** 里把 Source 设为 `main` 分支根目录，几分钟后即可通过
`https://<用户名>.github.io/<仓库名>/` 访问。

### 上线前必须处理

1. **图片体积**：现在每张约 2 MB，几百张就是 GB 级。建议转 WebP：
   ```powershell
   # 有 ImageMagick 的情况下
   magick mogrify -format webp -quality 82 images\*.png
   ```
   然后批量把 JSON 里的 `.png` 改成 `.webp`。

2. **README 里写清版权与免责**：图片为作者用 AI 工具自主生成，机制描述基于所引文献整理，
   属原理示意而非文献原图。仓库根目录放一份 `LICENSE`（建议 CC BY-NC 4.0，禁止商用）。

3. **不要上传受版权保护的文献原图**——只放自己重绘/生成的版本。

## 后续扩展方向

- 条目多了之后加"机制标签反向索引页"（点标签看所有相关条目）
- 加对比视图（同一类别的多个机制并排看差异）
- 迁移到 Astro/Hugo：把每条记录拆成独立 Markdown，构建时自动生成页面
