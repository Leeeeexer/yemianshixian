<template>
  <div class="task-list">
    <div 
      v-for="task in tasks" 
      :key="task.id"
      class="task-item"
      :class="{ completed: task.completed }"
    >
      <el-checkbox 
        :model-value="task.completed"
        @change="$emit('toggle', task.id)"
      />
      <div class="task-info">
        <div class="task-name">{{ task.name }}</div>
        <div class="task-time">预计 {{ task.time }}</div>
      </div>
      <el-tag 
        :type="getPriorityType(task.priority)" 
        size="small"
        effect="plain"
      >
        {{ getPriorityLabel(task.priority) }}
      </el-tag>
      <el-button 
        :icon="Delete" 
        circle 
        size="small"
        @click="$emit('delete', task.id)"
      />
    </div>
    
    <el-empty v-if="tasks.length === 0" description="暂无任务" />
  </div>
</template>

<script setup>
import { Delete } from '@element-plus/icons-vue'

defineProps({
  tasks: Array
})

defineEmits(['toggle', 'delete'])

const getPriorityType = (priority) => {
  const types = {
    high: 'danger',
    medium: 'warning',
    low: 'success'
  }
  return types[priority] || 'info'
}

const getPriorityLabel = (priority) => {
  const labels = {
    high: '高',
    medium: '中',
    low: '低'
  }
  return labels[priority] || priority
}
</script>

<style scoped>
.task-list {
  max-height: 400px;
  overflow-y: auto;
}

.task-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 0;
  border-bottom: 1px solid #f0f0f0;
  transition: background 0.2s;
}

.task-item:last-child {
  border-bottom: none;
}

.task-item:hover {
  background: #fafafa;
  margin: 0 -20px;
  padding: 12px 20px;
}

.task-item.completed .task-name {
  text-decoration: line-through;
  color: #999;
}

.task-item.completed .task-time {
  text-decoration: line-through;
}

.task-info {
  flex: 1;
}

.task-name {
  font-weight: 500;
  color: #2d3748;
  margin-bottom: 4px;
}

.task-time {
  font-size: 12px;
  color: #a0aec0;
}
</style>