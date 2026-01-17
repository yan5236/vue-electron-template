# Vue Electron Template

这是一个基于 Vue 3 + Electron 的现代化桌面应用开发模板，使用 Vite 作为构建工具，TypeScript 作为主要开发语言。该模板提供了一套完整的开发架构，帮助开发者快速构建跨平台的桌面应用程序。

## 技术栈

| 技术 | 用途 |
|------|------|
| Vue 3 | 前端框架 |
| Electron | 桌面应用框架 |
| Vite | 构建工具 |
| TypeScript | 类型安全 |
| Vue Router | 路由管理 |
| Pinia | 状态管理 |
| TailwindCSS | 样式框架 |
| electron-builder | 应用打包 |

## 功能特点

- **前后端分离架构**：Vue 端和 Electron 主进程代码分离，便于维护和测试
- **完整的类型支持**：Vue 和 Electron 代码均采用 TypeScript 编写
- **现代化开发体验**：热重载、快速构建
- **多平台打包支持**：支持 Windows、macOS、Linux 平台打包
- **开箱即用**：集成路由、状态管理、样式框架

## 快速开始

### 环境要求

- Node.js 版本：>= 20.19.0 或 >= 22.12.0
- 操作系统：Windows / macOS / Linux

### 安装依赖

```bash
npm install
```

### 开发模式

#### 纯前端开发（仅运行 Vue）

```bash
npm run dev:vue
```

#### 完整应用开发（运行 Electron）

```bash
npm run dev:electron
```

## 构建与打包

### 开发环境构建

```bash
npm run build
```

### 生产环境打包

#### 打包所有平台

```bash
npm run build:all:prod
```

#### 分别打包各平台

```bash
# Windows 版本
npm run dist:win

# macOS 版本
npm run dist:mac

# Linux 版本
npm run dist:linux
```

## 项目结构

```
vue-electron-template/
├── src/
│   ├── electron/          # Electron 主进程代码
│   │   ├── main.ts        # 应用入口文件
│   │   └── util.ts        # 主进程工具函数
│   └── vue/               # Vue 前端代码
│       ├── css/           # 全局样式
│       ├── router/        # 路由配置
│       ├── stores/        # Pinia 状态管理
│       ├── App.vue        # 根组件
│       └── main.ts        # Vue 入口文件
├── public/                # 静态资源
├── electron-builder.json  # electron-builder 配置
├── vite.config.ts         # Vite 配置
├── tsconfig.app.json      # Vue TypeScript 配置
├── tsconfig.electron.json # Electron TypeScript 配置
└── tsconfig.json          # 基础 TypeScript 配置
```

## 推荐 IDE 配置

- [VS Code](https://code.visualstudio.com/)
- [Vue - Official](https://marketplace.visualstudio.com/items?itemName=Vue.volar) VS Code 插件（请禁用 Vetur）

### VS Code 推荐设置

在 `.vscode/settings.json` 中添加以下配置以获得更好的开发体验：

```json
{
  "typescript.preferences.importModuleSpecifier": "non-relative",
  "vue.inlayHints.missingProps": false,
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  }
}
```

## 常用命令速查

| 命令 | 说明 |
|------|------|
| `npm run dev:vue` | 启动 Vue 开发服务器 |
| `npm run dev:electron` | 启动 Electron 开发环境 |
| `npm run build` | 构建生产版本（Vue） |
| `npm run build:all` | 构建 Vue 和 Electron |
| `npm run lint` | 代码检查并自动修复 |
| `npm run dist:win` | 打包 Windows 应用 |
| `npm run dist:mac` | 打包 macOS 应用 |
| `npm run dist:linux` | 打包 Linux 应用 |

## 文档与资源

- [Vue 3 文档](https://cn.vuejs.org/)
- [Electron 文档](https://www.electronjs.org/docs)
- [Vite 文档](https://cn.vite.dev/)
- [TypeScript 文档](https://www.typescriptlang.org/docs/)
- [Vue Router 文档](https://router.vuejs.org/zh/)
- [Pinia 文档](https://pinia.vuejs.org/zh/)
- [TailwindCSS 文档](https://tailwindcss.com/)
- [electron-builder 文档](https://www.electron.build/)

## License

MIT
