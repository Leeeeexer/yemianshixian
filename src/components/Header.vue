<template>
  <header class="header">
    <div class="left">
      <el-button 
        :icon="Menu" 
        circle 
        @click="$emit('toggle-sidebar')"
        class="toggle-btn"
      />
      <el-input
        v-model="searchText"
        placeholder="搜索计划、任务..."
        :prefix-icon="Search"
        class="search-input"
        clearable
      />
    </div>
    
    <div class="right">
      <el-badge :value="3" class="notification-badge">
        <el-button :icon="Bell" circle />
      </el-badge>
      <el-button :icon="Setting" circle />
      <el-dropdown>
        <el-avatar :size="40" src="https://cube.elemecdn.com/0/88/03b0d39583f48206768a7534e55bcpng.png" />
        <template #dropdown>
          <el-dropdown-menu>
            <el-dropdown-item>个人中心</el-dropdown-item>
            <el-dropdown-item>账号设置</el-dropdown-item>
            <el-dropdown-item divided>退出登录</el-dropdown-item>
          </el-dropdown-menu>
        </template>
      </el-dropdown>
    </div>
  </header>
</template>

<script setup>
import { ref } from 'vue'
import { Menu, Search, Bell, Setting } from '@element-plus/icons-vue'

defineEmits(['toggle-sidebar'])

const searchText = ref('')
</script>

<style scoped>
.header {
  background: white;
  padding: 15px 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
  position: sticky;
  top: 0;
  z-index: 100;
}

.left {
  display: flex;
  align-items: center;
  gap: 15px;
}

.toggle-btn {
  display: none;
}

.search-input {
  width: 300px;
}

.right {
  display: flex;
  align-items: center;
  gap: 15px;
}

.notification-badge :deep(.el-badge__content) {
  background-color: #ff4757;
}

/* 响应式 */
@media (max-width: 768px) {
  .toggle-btn {
    display: flex;
  }
  
  .search-input {
    width: 200px;
  }
}

@media (max-width: 480px) {
  .search-input {
    width: 150px;
  }
}
</style>