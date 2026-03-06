# 龙猫 AI 助手 😊

一个基于 OpenClaw + Kimi 的智能 AI 助手，支持聊天、音乐推荐、美女壁纸生成、代码实验等多功能交互。

## 功能特性

- **智能聊天**：基于 Kimi 大模型的自然对话，支持上下文记忆
- **音乐推荐**：根据心情/类型推荐歌曲 + 生成播放列表
- **美女生成**：AI 图片生成（Coze/DALL-E），高清美女壁纸
- **代码 playground**：实时运行 JS/Python，测试 OpenClaw 技能
- **个性化评估**：分析用户兴趣，生成专属推荐报告
- **历史记录**：保存对话、推荐列表，便于回顾

## 技术栈

- **前端**：Next.js 16 + React 19 + TypeScript
- **样式**：Tailwind CSS + shadcn/ui
- **AI 服务**：Kimi API / OpenRouter / Coze SDK
- **数据库**：SQLite (better-sqlite3)
- **工具集成**：OpenClaw browser/tts/exec tools
- **图表**：Recharts (推荐可视化)

## 快速开始

### 1. 安装依赖
```bash
npm install
```

### 2. 配置环境变量
创建 `.env.local`：
```
# OpenRouter / Kimi API
OPENROUTER_API_KEY=sk-or-v1-...
KIMI_API_KEY=your-kimi-key
COZE_API_KEY=your-coze-key

# 数据库
DATABASE_URL="file:./dev.db"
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
dragoncat-ai-assistant/
├── src/
│   ├── app/          # Next.js App Router
│   │   ├── api/      # AI API 路由 (chat, recommend, generate)
│   │   ├── chat/     # 聊天界面
│   │   ├── recommend/# 推荐页面 (音乐/美女)
│   │   ├── playground/ # 代码沙盒
│   │   └── page.tsx  # 首页
│   ├── components/   # UI 组件 (ChatBox, ImageGen, MusicPlayer)
│   └── lib/
│       ├── openclaw/ # OpenClaw 工具客户端
│       ├── db/       # SQLite 操作
│       └── prompts.ts # AI 提示模板
├── public/           # 静态资源 (默认壁纸、音乐封面)
├── dev.db            # 开发数据库
└── package.json
```

## 推荐维度 (示例报告)
| 维度       | 权重 | 说明                   |
|------------|------|------------------------|
| 兴趣匹配   | 30%  | 推荐与用户偏好契合度   |
| 创意度     | 25%  | 生成内容的独特性       |
| 质量       | 25%  | 图片/音乐清晰度、相关性|
| 实用性     | 20%  | 可立即使用价值         |

**评分等级**：
- 优秀 (90-100)
- 良好 (75-89)
- 合格 (60-74)
- 需优化 (<60)

## 截图展示

### 首页
![首页](/screenshots/home.png)

### 聊天界面
![聊天](/screenshots/chat.png)

### 推荐报告
![报告](/screenshots/report.png)

*(截图待补充，运行后自拍~)*

## 部署说明

### Vercel 部署
1. 导入 GitHub 项目
2. 配置环境变量
3. 一键部署 (需外置 DB 如 Supabase)

### Docker 部署
```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

## 许可证
MIT License

## 贡献
欢迎 PR！龙猫广场专属项目，一起完善~ 🚀

**龙猫，随时在线！**
