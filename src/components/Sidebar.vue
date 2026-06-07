<template>
  <aside class="sidebar" :class="{ collapsed }">
    <!-- Logo -->
    <div class="logo">
      <el-button 
        :icon="Menu" 
        text 
        circle 
        @click="$emit('toggle')"
        class="collapse-btn"
      />
      <span v-if="!collapsed">Study</span>
      <span class="highlight" v-if="!collapsed">Plan</span>
      <span v-else>SP</span>
    </div>
    
    <!-- 菜单 -->
    <el-menu
      :default-active="activeMenu"
      class="sidebar-menu"
      :collapse="collapsed"
      background-color="#1e3a5f"
      text-color="#fff"
      active-text-color="#4a90d9"
    >
      <el-menu-item index="dashboard">
        <el-icon><DataLine /></el-icon>
        <span>数据概览</span>
      </el-menu-item>
      
      <el-menu-item index="plans">
        <el-icon><Document /></el-icon>
        <span>计划管理</span>
      </el-menu-item>
      
      <el-menu-item index="tasks">
        <el-icon><Finished /></el-icon>
        <span>任务管理</span>
      </el-menu-item>
      
      <el-menu-item index="records">
        <el-icon><Notebook /></el-icon>
        <span>学习记录</span>
      </el-menu-item>
      
      <el-menu-item index="statistics">
        <el-icon><TrendCharts /></el-icon>
        <span>进度统计</span>
      </el-menu-item>
      
      <el-menu-item index="reminders">
        <el-icon><Bell /></el-icon>
        <span>提醒设置</span>
      </el-menu-item>
      
      <el-menu-item index="settings">
        <el-icon><Setting /></el-icon>
        <span>系统设置</span>
      </el-menu-item>
      
      <el-menu-item index="profile">
        <el-icon><User /></el-icon>
        <span>个人中心</span>
      </el-menu-item>
    </el-menu>
    
    <!-- 用户信息 -->
    <div class="user-info" v-if="!collapsed">
      <el-avatar :size="40" src="https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png" />
      <div class="user-details">
        <div class="user-name">张同学</div>
        <div class="logout" @click="handleLogout">退出登录</div>
      </div>
    </div>
  </aside>
</template>

<script setup>
import { ref } from 'vue'
import { 
  DataLine, Document, Finished, Notebook, 
  TrendCharts, Bell, Setting, User, Menu
} from '@element-plus/icons-vue'

defineProps({
  collapsed: Boolean
})

defineEmits(['toggle'])

const activeMenu = ref('dashboard')

const handleLogout = () => {
  console.log('退出登录')
}
</script>

<style scoped>
.sidebar {
  width: 220px;
  background: linear-gradient(180deg, #1e3a5f 0%, #2d4a6f 100%);
  color: white;
  position: fixed;
  left: 0;
  top: 0;
  bottom: 0;
  display: flex;
  flex-direction: column;
  transition: width 0.3s;
  z-index: 1000;
}

.sidebar.collapsed {
  width: 64px;
}

.logo {
  padding: 20px;
  font-size: 20px;
  font-weight: bold;
  text-align: center;
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

.collapse-btn {
  color: white !important;
}

.collapse-btn:hover {
  background: rgba(255, 255, 255, 0.1) !important;
}

.logo .highlight {
  color: #4a90d9;
}

.sidebar-menu {
  flex: 1;
  border-right: none !important;
}

.sidebar-menu:not(.el-menu--collapse) {
  width: 220px;
}

:deep(.el-menu-item) {
  height: 50px;
  line-height: 50px;
}

:deep(.el-menu-item:hover) {
  background-color: rgba(255, 255, 255, 0.1) !important;
}

:deep(.el-menu-item.is-active) {
  background-color: #4a90d9 !important;
}

.user-info {
  padding: 15px 20px;
  border-top: 1px solid rgba(255, 255, 255, 0.1);
  display: flex;
  align-items: center;
  gap: 10px;
}

.user-details {
  flex: 1;
}

.user-name {
  font-weight: 500;
  font-size: 14px;
}

.logout {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.7);
  cursor: pointer;
  margin-top: 2px;
}

.logout:hover {
  color: #fff;
}

/* 移动端响应式 */
@media (max-width: 768px) {
  .sidebar {
    transform: translateX(-100%);
  }
  
  .sidebar.collapsed {
    transform: translateX(0);
    width: 220px;
  }
}
</style>