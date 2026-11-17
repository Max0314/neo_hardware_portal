# 自托管静态资源

构建时由 `npm run sync-vendor`（或 `vite build` 自动调用）从 `node_modules` 复制：

- `xlsx.full.min.js` ← `xlsx`
- `fontawesome/css`、`fontawesome/webfonts` ← `@fortawesome/fontawesome-free`
- `file-saver/FileSaver.min.js` ← `file-saver`
- `jspdf/jspdf.umd.min.js` ← `jspdf`

首次开发请执行：`npm install && npm run sync-vendor`

上述资源由依赖和同步脚本管理，不手工维护。`fontawesome/`、`file-saver/`、`jspdf/` 为忽略的构建产物，生产构建会重新生成。
