# PicVault · 个人图床

存放个人截图、报告配图与素材的 GitHub 图床仓库，通过 [jsDelivr](https://www.jsdelivr.com/) 加速访问。

## CDN 前缀

```
https://cdn.jsdelivr.net/gh/maozuxiao/PicVault@main/<文件路径>
```

Markdown 引用示例：

```markdown
![](https://cdn.jsdelivr.net/gh/maozuxiao/PicVault@main/images/2026-12-26/example.png)
```

备用直链（raw.githubusercontent.com）：

```
https://raw.githubusercontent.com/maozuxiao/PicVault/main/<文件路径>
```

## 目录约定

| 目录 | 用途 |
|---|---|
| `images/<yyyy-MM-dd>/` | 日常截图、临时图片、单张上传 |
| `reports/<主题>-<日期>/` | 报告 / 交付文档配图，按组归档 |
| 其他 | 按项目自建，建议使用 ASCII 短名 |

## 上传方式

### PicGo

- 仓库：`maozuxiao/PicVault`
- 分支：`main`
- 自定义域名：`https://cdn.jsdelivr.net/gh/maozuxiao/PicVault`
- Token 需要该仓库的 `contents` 写权限

### 本机脚本

```powershell
$up = "C:\Users\streamax\.config\opencode\skills\image-bed-upload\scripts\upload.ps1"
pwsh -NoProfile -File $up -Path "C:\path\to\shot.png" -Repo "maozuxiao/PicVault"
```

指定归档目录：

```powershell
pwsh -NoProfile -File $up -Path "C:\path\to\images" -Repo "maozuxiao/PicVault" -Prefix "reports/demo-20261226"
```

## 注意事项

- 单文件建议 ≤ 30 MB（GitHub Contents API 上限），硬上限 100 MB；大图先压缩或裁剪。
- 文件名建议使用 ASCII 短名，避免空格、中文或特殊字符导致 URL 编码问题。
- jsDelivr 对新文件可能有短暂缓存延迟，刚上传完若 404 可稍等重试，或先用 raw 直链。
- 仓库体积建议控制在 1 GB 以内。
