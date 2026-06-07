<template>
  <div class="layout">
    <!-- 左侧导航栏 -->
    <Sidebar :collapsed="isCollapsed" @toggle="isCollapsed = !isCollapsed" />
    
    <!-- 主内容区域 -->
    <div class="main-container" :class="{ collapsed: isCollapsed }">
      <!-- 顶部导航栏 -->
      <Header @toggle-sidebar="isCollapsed = !isCollapsed" />
      
      <!-- 主内容 -->
      <main class="content">
        <Dashboard />
      </main>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import Sidebar from './components/Sidebar.vue'
import Header from './components/Header.vue'
import Dashboard from './components/Dashboard.vue'

const isCollapsed = ref(false)
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background-color: #f5f7fa;
}

.layout {
  display: flex;
  min-height: 100vh;
}

.main-container {
  flex: 1;
  margin-left: 220px;
  transition: margin-left 0.3s;
  display: flex;
  flex-direction: column;
}

.main-container.collapsed {
  margin-left: 64px;
}

.content {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
  background-color: #f5f7fa;
}

/* 响应式布局 */
@media (max-width: 768px) {
  .main-container {
    margin-left: 0;
  }
  
  .main-container.collapsed {
    margin-left: 0;
  }
}
</style>