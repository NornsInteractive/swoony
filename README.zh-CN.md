# Swoony

[English](README.md)

面向成年人匿名一对一聊天的展示项目，**未上线**（历史开发记录描述构建与测试）。昵称、性别/年龄/国家及 18+ 确认、在线列表、筛选、私聊、输入/已读状态、内容检查、限流、屏蔽举报、Turnstile 与会话约束。普通UI聊天结束后消失，但设计保留加密连接记录和消息存档供受控管理端读取；不能声称零保留/完全匿名。管理端 /s-admin，Cloudflare Access；法律依据为原设计记录，不是本次法律合规结论。

## 本地体验
Node.js 22+：
```sh
npm install
cp .dev.vars.example .dev.vars
npx wrangler d1 migrations apply swoony --local
npm run dev
npm run check
```
打开 http://localhost:5173，两个独立浏览器模拟成年测试身份，发送无个人信息的短消息，检查输入/已读，测试屏蔽/举报及本机管理端。仅限独立测试库，/s-admin 本地免登录绝不能暴露生产。失败核查本地 D1 迁移、测试变量、Worker 与 WebSocket；不要关闭真实用户验证以排障。

## 架构与维护

React/Vite/Tailwind/shadcn/Zustand；Cloudflare Workers/TypeScript，Lobby/ChatRoom Durable Objects，D1、KV、R2；请求端/服务端检查，AES-GCM 存档、HMAC标识设计。测试：npm run test:web / npm run test:worker；npm run build。公开上线前须独立验证审核、合规/隐私、成年人访问、持续举报与处置能力。无真实聊天数据或正式发布测试。
[产品决策](CLAUDE.md) · [技术计划](docs/plan.md) · [管理员设计](docs/admin-plan.md) · [部署文档](docs/deployment.md) · [可视化流程](docs/visual-guide.html) · [MIT](LICENSE)。历史开发过程与设计学习总结保存在原英文 README。
