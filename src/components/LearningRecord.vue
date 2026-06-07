<template>
  <div class="learning-record">
    <div 
      v-for="record in records" 
      :key="record.id"
      class="record-item"
    >
      <div class="record-icon" :class="record.type">
        {{ record.icon }}
      </div>
      <div class="record-info">
        <div class="record-title">{{ record.title }}</div>
        <div class="record-desc">{{ record.desc }}</div>
      </div>
      <div class="record-time">{{ record.time }}</div>
    </div>
    
    <el-empty v-if="records.length === 0" description="暂无学习记录" />
  </div>
</template>

<script setup>
defineProps({
  records: Array
})
</script>

<style scoped>
.learning-record {
  max-height: 350px;
  overflow-y: auto;
}

.record-item {
  display: flex;
  align-items: center;
  gap: 15px;
  padding: 12px 0;
  border-bottom: 1px solid #f0f0f0;
}

.record-item:last-child {
  border-bottom: none;
}

.record-icon {
  width: 40px;
  height: 40px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 20px;
}

.record-icon.python {
  background: #e8f4fd;
}

.record-icon.reading {
  background: #fff3e0;
}

.record-icon.math {
  background: #e8f8f0;
}

.record-icon.english {
  background: #f3e8ff;
}

.record-info {
  flex: 1;
}

.record-title {
  font-weight: 500;
  color: #2d3748;
  margin-bottom: 4px;
}

.record-desc {
  font-size: 12px;
  color: #a0aec0;
}

.record-time {
  font-size: 13px;
  color: #718096;
  white-space: nowrap;
}
</style>