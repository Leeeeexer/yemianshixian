# StudyPlan - 个人学习计划管理助手

基于 Vue3 + Element Plus 实现的学习计划管理系统首页。

## 技术栈

- **Vue 3** - 渐进式 JavaScript 框架
- **Vite** - 下一代前端构建工具
- **Element Plus** - 基于 Vue 3 的组件库
- **CSS Grid/Flexbox** - 响应式布局

## 项目结构

```
studyplan-vue/
├── index.html              # HTML 入口
├── package.json            # 项目依赖
├── vite.config.js          # Vite 配置
└── src/
    ├── main.js             # 应用入口
    ├── App.vue             # 根组件
    └── components/
        ├── Sidebar.vue         # 左侧导航栏
        ├── Header.vue          # 顶部导航栏
        ├── Dashboard.vue       # 主内容区域
        ├── StatCard.vue        # 统计卡片
        ├── TaskList.vue        # 任务列表
        └── LearningRecord.vue  # 学习记录
```

## 快速开始

### 安装依赖

```bash
cd studyplan-vue
npm install
```

### 启动开发服务器

```bash
npm run dev
```

访问 http://localhost:3000 查看效果。

### 构建生产版本

```bash
npm run build
```

## 功能特性

- ✅ 响应式布局（桌面端 + 移动端）
- ✅ 可折叠侧边栏导航
- ✅ 数据统计卡片
- ✅ 学习趋势图表
- ✅ 任务列表（支持完成/删除）
- ✅ 学习记录时间线
- ✅ 快捷操作入口

## 响应式断点

| 屏幕尺寸 | 布局 |
|----------|------|
| > 1200px | 4列统计卡片，双栏内容 |
| 768px - 1200px | 2列统计卡片，单栏内容 |
| < 768px | 单列布局，可折叠导航 |

## 设计稿

使用 MasterGo AI 生成，详见 [实验报告.md](../实验报告.md)