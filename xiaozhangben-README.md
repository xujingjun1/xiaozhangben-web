# 小账本 Xiaozhangben

温暖的生活记账。一个简单、好用的个人记账 Web 应用，支持拍照识别账单。

在线体验：https://xiaozhangben-web.vercel.app

## 功能

- 日常收支记录与分类统计
- 拍照 OCR 识别账单，自动填入金额（百度 OCR / Tesseract）
- 账单分享与二维码
- Web 端与 Android 端（Capacitor 打包）共用一套代码

## 技术栈

- 前端：Vue 3 + TypeScript + Vite + Pinia + Vue Router
- 后端：Node.js + Express（`api/` 目录）
- 移动端：Capacitor（Android）
- 部署：Vercel（前端）+ Render（API）

## 本地运行

```bash
npm install
npm run dev:all   # 同时启动前端与 API
```

可选配置见 `api/.env.example`：复制为 `api/.env` 后填入百度 OCR
密钥等。不配置不影响核心记账功能。**不要把真实密钥提交到仓库。**

## 脚本

| 命令 | 说明 |
|---|---|
| `npm run dev` | 启动前端开发服务器 |
| `npm run dev:api` | 启动 API 服务 |
| `npm run build` | 构建生产版本 |
| `npm run check` | TypeScript 类型检查 |
| `npm test` | 运行测试 |

## License

MIT
