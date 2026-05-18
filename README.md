# 中国历史网站

这是一个纯静态网站，可以部署到 GitHub Pages、Netlify、Vercel 或其他静态托管平台。部署完成后，任何人拿到网址都可以直接访问，不需要你的电脑保持开机。

## 文件

- `index.html`：网站内容
- `styles.css`：页面样式和移动端适配
- `script.js`：时间轴筛选交互
- `assets/`：随网站一起发布的图片资源

## 最省事的上线方式

### 方案 A：GitHub Pages

1. 在 GitHub 新建一个公开仓库，例如 `china-history-site`。
2. 上传本文件夹里的 `index.html`、`styles.css`、`script.js`。
3. 打开仓库的 `Settings` → `Pages`。
4. 在 `Build and deployment` 中选择 `Deploy from a branch`。
5. Branch 选 `main`，文件夹选 `/root`，保存。
6. 等待 1 到 3 分钟，网址会类似 `https://你的用户名.github.io/china-history-site/`。

### 方案 B：Netlify Drop

1. 打开 `https://app.netlify.com/drop`。
2. 把这个文件夹拖进去。
3. Netlify 会生成一个公网网址。登录账号后可以保留并改成更好记的域名。

### 方案 C：Vercel

1. 把本文件夹放到 GitHub 仓库。
2. 在 Vercel 里导入这个仓库。
3. Framework 选择 `Other`，保持默认部署即可。

如果你希望我继续帮你部署到某个平台，需要你在对应平台完成登录或授权。

## 图片来源

- 长城：Severin.stalder / Wikimedia Commons / CC BY-SA 3.0
- 兵马俑：Jmhullot / Wikimedia Commons / CC BY 3.0
- 清院本清明上河图局部：National Palace Museum reproduction / Wikimedia Commons / Public Domain Mark 1.0
- 故宫神武门：Kallgan / Wikimedia Commons / CC BY-SA 3.0 或 GFDL
