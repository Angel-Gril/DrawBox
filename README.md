<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/sakura-banner-dark.svg">
    <img src="./assets/sakura-banner-light.svg" alt="DrawBox Sakura Banner" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://angel-gril.github.io/DrawBox/"><img src="https://img.shields.io/badge/Live%20Gallery-angel--gril.github.io%2FDrawBox-F06292?style=flat-square&labelColor=FFF0F5" alt="Live Demo"></a>
  <img src="https://img.shields.io/badge/Prompts-5%2C000%2B-6BB8F6?style=flat-square&labelColor=E5F4FF" alt="5000+ Prompts">
  <img src="https://img.shields.io/badge/Images-20%2C070-5DC2A0?style=flat-square&labelColor=E4F8F0" alt="20070 Images">
  <a href="https://github.com/Angel-Gril/DrawBox/stargazers"><img src="https://img.shields.io/github/stars/Angel-Gril/DrawBox?style=flat-square&color=F0B156&labelColor=FFF4DF" alt="GitHub stars"></a>
</p>

# DrawBox

DrawBox 是一个纯静态 AI 提示词画廊，使用 HTML、CSS、JavaScript 和 JSON 数据构建。

在线地址：https://angel-gril.github.io/DrawBox/

## 功能

- 分类浏览与全文搜索
- 完整素材库：浏览 20,070 张独立备份图片
- 详情查看与图片灯箱
- 本地收藏，无需账号
- 深色模式

## Codex Skill

仓库内含 `skills/drawbox-prompt-match`，用于将上传的参考图转换为视觉 JSON、匹配 DrawBox 提示词，并整理可继续用于图像生成的 prompt。

安装到本机 Codex 技能目录：

```powershell
Copy-Item -Recurse -Force ".\skills\drawbox-prompt-match" "$env:USERPROFILE\.codex\skills\"
```

调用时可以让 Codex 使用 `$drawbox-prompt-match` 分析参考图并检索匹配提示词。该 skill 默认读取线上 DrawBox 数据，也支持通过 `--root` 使用本地仓库数据。

## Star History

<p align="center">
  <a href="https://www.star-history.com/#Angel-Gril/DrawBox&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Angel-Gril/DrawBox&type=Date&theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Angel-Gril/DrawBox&type=Date" />
      <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=Angel-Gril/DrawBox&type=Date" width="100%" />
    </picture>
  </a>
</p>
