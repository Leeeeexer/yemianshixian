<template>
  <div class="dashboard">
    <!-- 欢迎横幅 -->
    <div class="welcome-banner">
      <div class="banner-content">
        <h1>欢迎回来，张同学！</h1>
        <p>今天是 {{ currentDate }} · 已连续学习 <strong>15</strong> 天</p>
      </div>
      <div class="progress-badge">
        <el-progress 
          type="circle" 
          :percentage="68" 
          :width="80"
          :stroke-width="8"
          color="#fff"
        />
        <span class="progress-text">今日进度</span>
      </div>
    </div>
    
    <!-- 统计卡片 -->
    <div class="stats-grid">
      <StatCard 
        v-for="stat in stats" 
        :key="stat.title"
        :icon="stat.icon"
        :title="stat.title"
        :value="stat.value"
        :trend="stat.trend"
        :color="stat.color"
      />
    </div>
    
    <!-- 主内容区域 -->
    <div class="main-grid">
      <!-- 左侧：图表和任务 -->
      <div class="left-section">
        <!-- 学习趋势图表 -->
        <el-card class="chart-card">
          <template #header>
            <div class="card-header">
              <span>📊 学习趋势（近7天）</span>
              <el-radio-group v-model="chartPeriod" size="small">
                <el-radio-button label="day">日</el-radio-button>
                <el-radio-button label="week">周</el-radio-button>
                <el-radio-button label="month">月</el-radio-button>
              </el-radio-group>
            </div>
          </template>
          <div class="chart-container">
            <div class="chart-placeholder">
              <div class="chart-bars">
                <div 
                  v-for="(item, index) in chartData" 
                  :key="index"
                  class="bar"
                  :style="{ height: item.value + '%' }"
                >
                  <span class="bar-value">{{ item.hours }}h</span>
                </div>
              </div>
              <div class="chart-labels">
                <span v-for="(item, index) in chartData" :key="index">{{ item.label }}</span>
              </div>
            </div>
          </div>
        </el-card>
        
        <!-- 今日任务 -->
        <el-card class="task-card">
          <template #header>
            <div class="card-header">
              <span>✅ 今日任务</span>
              <el-button type="primary" size="small" :icon="Plus">添加任务</el-button>
            </div>
          </template>
          <TaskList :tasks="tasks" @toggle="handleTaskToggle" @delete="handleTaskDelete" />
        </el-card>
      </div>
      
      <!-- 右侧：快捷入口和学习记录 -->
      <div class="right-section">
        <!-- 快捷入口 -->
        <el-card class="quick-actions-card">
          <template #header>
            <span>⚡ 快捷入口</span>
          </template>
          <div class="quick-actions">
            <div 
              v-for="action in quickActions" 
              :key="action.name"
              class="action-btn"
              :style="{ backgroundColor: action.bgColor, color: action.color }"
              @click="handleQuickAction(action.name)"
            >
              <span class="action-icon">{{ action.icon }}</span>
              <span class="action-name">{{ action.name }}</span>
            </div>
          </div>
        </el-card>
        
        <!-- 学习记录 -->
        <el-card class="record-card">
          <template #header>
            <span>📚 学习记录</span>
          </template>
          <LearningRecord :records="learningRecords" />
        </el-card>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { Plus } from '@element-plus/icons-vue'
import StatCard from './StatCard.vue'
import TaskList from './TaskList.vue'
import LearningRecord from './LearningRecord.vue'

const currentDate = computed(() => {
  const now = new Date()
  const options = { year: 'numeric', month: 'long', day: 'numeric', weekday: 'long' }
  return now.toLocaleDateString('zh-CN', options)
})

const chartPeriod = ref('day')

// 统计数据
const stats = ref([
  { icon: '⏱️', title: '本月学习时长', value: '128小时', trend: '+12%', color: '#4a90d9' },
  { icon: '✅', title: '已完成任务', value: '45个', trend: '+8%', color: '#28a745' },
  { icon: '🔥', title: '连续打卡', value: '15天', trend: '保持中', color: '#ff9800' },
  { icon: '📚', title: '在研课程', value: '12个', trend: '+2', color: '#9c27b0' }
])

// 图表数据
const chartData = ref([
  { label: '周一', value: 60, hours: 3 },
  { label: '周二', value: 80, hours: 4 },
  { label: '周三', value: 70, hours: 3.5 },
  { label: '周四', value: 90, hours: 4.5 },
  { label: '周五', value: 50, hours: 2.5 },
  { label: '周六', value: 100, hours: 5 },
  { label: '周日', value: 75, hours: 3.8 }
])

// 任务列表
const tasks = ref([
  { id: 1, name: '完成 Python 基础教程第5章', time: '45分钟', priority: 'medium', completed: true },
  { id: 2, name: '阅读《深度学习》第3章', time: '30分钟', priority: 'low', completed: true },
  { id: 3, name: '完成算法练习 10 道', time: '60分钟', priority: 'high', completed: false },
  { id: 4, name: '复习英语单词 50 个', time: '25分钟', priority: 'medium', completed: false },
  { id: 5, name: '观看机器学习课程第8节', time: '40分钟', priority: 'low', completed: false }
])

// 快捷入口
const quickActions = ref([
  { name: '开始学习', icon: '▶️', color: '#4a90d9', bgColor: '#e8f4fd' },
  { name: '新建任务', icon: '➕', color: '#28a745', bgColor: '#e8f8f0' },
  { name: '日程安排', icon: '📅', color: '#ff9800', bgColor: '#fff3e0' },
  { name: '学习笔记', icon: '📝', color: '#9c27b0', bgColor: '#f3e8ff' }
])

// 学习记录
const learningRecords = ref([
  { id: 1, icon: '🐍', title: 'Python 编程练习', desc: '完成了 15 道练习题，正确率 86%', time: '2小时前', type: 'python' },
  { id: 2, icon: '📖', title: '《深度学习》阅读', desc: '阅读了第4章神经网络基础', time: '5小时前', type: 'reading' },
  { id: 3, icon: '🧮', title: '高数复习', desc: '复习了 40 个知识点', time: '昨天', type: 'math' },
  { id: 4, icon: '🔤', title: '英语单词背诵', desc: '背诵了第7单元', time: '昨天', type: 'english' }
])

const handleTaskToggle = (id) => {
  const task = tasks.value.find(t => t.id === id)
  if (task) task.completed = !task.completed
}

const handleTaskDelete = (id) => {
  tasks.value = tasks.value.filter(t => t.id !== id)
}

const handleQuickAction = (name) => {
  console.log('快捷操作:', name)
}
</script>

<style scoped>
.dashboard {
  max-width: 1400px;
  margin: 0 auto;
}

/* 欢迎横幅 */
.welcome-banner {
  background: linear-gradient(135deg, #4a90d9 0%, #1e3a5f 100%);
  color: white;
  padding: 25px 30px;
  border-radius: 12px;
  margin-bottom: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.banner-content h1 {
  font-size: 24px;
  margin-bottom: 8px;
}

.banner-content p {
  opacity: 0.9;
  font-size: 14px;
}

.banner-content strong {
  color: #ffd700;
}

.progress-badge {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.progress-text {
  font-size: 12px;
  opacity: 0.9;
}

/* 统计卡片网格 */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  margin-bottom: 20px;
}

/* 主内容网格 */
.main-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 20px;
}

.left-section,
.right-section {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

/* 卡片头部 */
.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* 图表 */
.chart-card {
  min-height: 300px;
}

.chart-container {
  height: 200px;
}

.chart-placeholder {
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
}

.chart-bars {
  display: flex;
  justify-content: space-around;
  align-items: flex-end;
  height: 160px;
  padding: 0 10px;
}

.bar {
  width: 40px;
  background: linear-gradient(180deg, #4a90d9 0%, #6ba3e0 100%);
  border-radius: 4px 4px 0 0;
  position: relative;
  transition: height 0.3s;
}

.bar:hover {
  background: linear-gradient(180deg, #3a7bc8 0%, #5a93d0 100%);
}

.bar-value {
  position: absolute;
  top: -25px;
  left: 50%;
  transform: translateX(-50%);
  font-size: 12px;
  color: #666;
  white-space: nowrap;
}

.chart-labels {
  display: flex;
  justify-content: space-around;
  padding-top: 10px;
  font-size: 12px;
  color: #999;
}

/* 快捷入口 */
.quick-actions {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
}

.action-btn {
  padding: 15px;
  border-radius: 10px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.action-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.action-icon {
  font-size: 24px;
}

.action-name {
  font-size: 13px;
  font-weight: 500;
}

/* 响应式布局 */
@media (max-width: 1200px) {
  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  
  .main-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 768px) {
  .welcome-banner {
    flex-direction: column;
    text-align: center;
    gap: 20px;
  }
  
  .stats-grid {
    grid-template-columns: 1fr;
  }
  
  .chart-bars {
    padding: 0;
  }
  
  .bar {
    width: 30px;
  }
}

@media (max-width: 480px) {
  .quick-actions {
    grid-template-columns: 1fr;
  }
}
</style>