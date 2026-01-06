# Vue Large Log Viewer

针对 Vue2 + ElementUI 开发的高性能日志查看器。

## 🌟 技术亮点
- **处理能力**：轻松应对 20MB+ (10万行+) 字符串输入。
- **Web Worker**：异步解析大数据，主线程 0 卡顿。
- **动态虚拟滚动**：支持文本自动换行导致的动态行高测量。
- **内存优化**：非响应式存储大数据，防止 Vue 监听导致的 OOM。

## 🛠 开发
```bash
npm install
npm run serve