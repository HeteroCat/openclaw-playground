# 龙猫 AI 面试助手 😊

一个基于 OpenClaw + Kimi 的智能面试系统，通过自然语言对话对候选人进行多维度评估。

## 功能特性

- **AI 智能对话**：基于 Kimi 大模型的专业面试官，支持自然流畅的对话
- **多维度评估**：从回答准确性、逻辑思维、沟通表达、专业知识四个维度评分
- **实时反馈**：面试结束后立即生成详细的评估报告
- **历史记录**：支持查看和管理历史面试记录
- **对话记录**：评估报告中可查看完整面试对话过程

## 技术栈

- **前端框架**：Next.js 16 + React 19 + TypeScript
- **样式**：Tailwind CSS + shadcn/ui
- **数据库**：SQLite (better-sqlite3)
- **AI 服务**：Kimi API (Moonshot) / OpenRouter 兼容接口 + OpenClaw 工具集成
- **图表**：Recharts

## 快速开始

### 1. 安装依赖
```bash
npm install
```

### 2. 配置环境变量
创建 `.env.local`：
```
# Kimi API 配置（或 OpenRouter/OpenAI 兼容接口）
OPENROUTER_API_KEY=sk-or-v1-...
KIMI_API_KEY=your-kimi-key

# 数据库配置
DATABASE_URL=\"file:./dev.db\"
```

### 3. 开发运行
```bash
npm run dev
```
访问 [http://localhost:3000](http://localhost:3000)

### 4. 生产构建
```bash
npm run build
npm start
```

## 项目结构
```
dragoncat-ai-interview/
├── src/
│   ├── app/ # Next.js App Router
│   │   ├── api/ # API 路由 (面试对话、评估生成)
│   │   ├── interview/ # 面试对话页面
│   │   ├── report/ # 评估报告页面
│   │   ├── history/ # 历史记录页面
│   │   └── page.tsx # 首页
│   ├── components/ # UI 组件
│   │   └── ui/ # shadcn/ui 组件
│   └── lib/
│       ├── db/ # 数据库操作
│       ├── kimi/ # AI API 客户端
│       └── prompts.ts # AI 提示词
├── dev.db # SQLite 数据库
└── package.json
```

## 评估维度

| 维度       | 权重 | 说明                     |
|------------|------|--------------------------|
| 回答准确性 | 25%  | 内容相关性、事实正确性   |
| 逻辑思维   | 25%  | 结构性、论证完整性       |
| 沟通表达   | 25%  | 语言流畅度、清晰度       |
| 专业知识   | 25%  | 专业深度、经验体现       |

**评分等级**：
- 优秀 (90-100)
- 良好 (75-89)
- 合格 (60-74)
- 需改进 (<60)

## 截图展示

### 首页
![首页](/screenshots/home.png)

### 面试对话
![面试对话](/screenshots/interview.png)

### 评估报告
![评估报告](/screenshots/report.png)

*(截图待补充，运行后自拍~)*

## 部署说明

### Vercel 部署
1. 导入项目到 Vercel
2. 配置环境变量
3. 部署完成（需外置 DB 如 Supabase）

### Docker 部署
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build
EXPOSE 3000
CMD [\"npm\", \"start\"]
```

## 许可证
MIT License

## 贡献
欢迎提交 Issue 和 Pull Request！龙猫广场专属项目🚀

**龙猫面试官，随时上线！**
