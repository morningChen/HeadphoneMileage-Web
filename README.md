# Headphone Mileage 官网

静态网站包含英文产品首页、隐私政策和 GitHub Pages 部署工作流。无需安装依赖。

## 部署

1. 在 GitHub 创建独立仓库，将本目录内容推送到 `main` 分支。
2. 在仓库 Settings → Pages 的 Build and deployment 中选择 GitHub Actions。
3. 在 Actions 查看部署结果。首次部署可通过 Run workflow 手动触发。
4. 项目站点通常位于 `https://<用户名>.github.io/<仓库名>/`，隐私政策位于同一路径下的 `privacy.html`。以工作流实际输出地址为准。
5. 在 Google Play Console 填入公开隐私政策地址。商店联系邮箱需与开发者实际联系方式一致。

## 本地预览

直接用浏览器打开 `index.html`。页面使用相对路径，支持 GitHub Pages 的项目子目录。

## 发布说明

网站未添加分析脚本、外部字体或第三方资源。首页图形为示意图。应用商店链接待应用发布后添加。
