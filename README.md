# AI生成图片鉴定猫 - 官方网站

这是AI生成图片鉴定猫应用的官方支持网站，包含技术支持页面和隐私政策，满足App Store上架要求。

## 网站特性

- 📱 响应式设计，支持移动端和桌面端
- 🎨 现代化UI设计，简洁美观
- 🔒 完整的隐私政策页面
- 🛠️ 详细的技术支持信息
- ⚡ 快速加载，优化性能
- 🌐 GitHub Pages自动部署

## 页面结构

- `index.html` - 首页，介绍应用功能和特色
- `support.html` - 技术支持页面，包含FAQ和联系方式
- `privacy.html` - 隐私政策页面，符合App Store要求
- `styles.css` - 样式文件，现代化设计

## 部署说明

### 自动部署（推荐）

1. 将代码推送到GitHub仓库的main分支
2. GitHub Actions会自动构建和部署到GitHub Pages
3. 访问 `https://[username].github.io/[repository-name]` 查看网站

### 手动启用GitHub Pages

1. 进入仓库的Settings页面
2. 滚动到Pages部分
3. 在Source下选择"GitHub Actions"
4. 保存设置

### 自定义域名（可选）

如果你有自定义域名：

1. 编辑`CNAME`文件，取消注释并替换为你的域名
2. 在你的域名DNS设置中添加CNAME记录指向GitHub Pages

## 本地开发

直接用浏览器打开`index.html`文件即可预览网站。

或者使用简单的HTTP服务器：

```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve .

# 然后访问 http://localhost:8000
```

## App Store要求

该网站满足App Store应用上架的所有要求：

- ✅ 技术支持页面（support.html）
- ✅ 隐私政策页面（privacy.html）
- ✅ 联系方式信息
- ✅ 应用功能说明
- ✅ 系统要求说明

## 联系方式

- 技术支持：support@aidetectioncat.com
- 隐私问题：privacy@aidetectioncat.com
- 商务合作：business@aidetectioncat.com

## 许可证

© 2024 AI生成图片鉴定猫. 保留所有权利.