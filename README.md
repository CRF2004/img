# CRF2004 Markdown Image Host

Dedicated public image hosting repository for Markdown documents, served via GitHub Pages at:

```
https://crf2004.github.io/img/
```

## PicList / PicGo GitHub 图床配置

| 配置项 | 填写内容 |
| :--- | :--- |
| 仓库名 (`repo`) | `CRF2004/img` |
| 分支名 (`branch`) | `main` |
| Token (`token`) | 仅授权 `CRF2004/img` 仓库 `Contents: Read and write` 的 Fine-grained PAT |
| 存储路径 (`path`) | `uploads/`（或留空） |
| 自定义域名 (`customUrl`) | `https://crf2004.github.io/img` |

> 建议在 PicList 中开启「上传前重命名（时间戳/随机名）」以避免截图重名冲突，并可开启 WebP 压缩减小体积。

## Typora 0.11.18 (beta) 配置

打开 **文件 → 偏好设置 → 图像**：
1. **插入图片时**：选择「上传图片」，并勾选「对本地位置的图片应用上述规则」。
2. **上传服务**：选择 **Custom Command（自定义命令）**，填入：
   - Windows：`"C:\Program Files\PicList\PicList.exe" upload`（按实际安装路径修改）
   - macOS：`/Applications/PicList.app/Contents/MacOS/PicList upload`
3. 点击 **验证图片上传选项** 确认成功即可。