<script setup>
defineProps({
  name: {
    type: String,
    required: true
  },
  studentId: {
    type: String,
    required: true
  },
  major: {
    type: String,
    required: true
  },
  className: {
    type: String,
    required: true
  },
  status: {
    type: String,
    default: 'pending'
  },
  baseScore: {
    type: Number,
    default: 0
  }
})

const getStatusClass = (status) => {
  return status === 'completed' ? 'status-completed' : 'status-pending'
}

const getStatusText = (status) => {
  return status === 'completed' ? '已完成' : '进行中'
}
</script>

<template>
  <div class="card">
    <h2 class="card-title">学生基本信息</h2>
    <div class="student-grid">
      <div class="info-item">
        <div class="info-label">姓名</div>
        <div class="info-value">{{ name }}</div>
      </div>
      <div class="info-item">
        <div class="info-label">学号</div>
        <div class="info-value">{{ studentId }}</div>
      </div>
      <div class="info-item">
        <div class="info-label">专业</div>
        <div class="info-value">{{ major }}</div>
      </div>
      <div class="info-item">
        <div class="info-label">班级</div>
        <div class="info-value">{{ className }}</div>
      </div>
      <div class="info-item">
        <div class="info-label">实验状态</div>
        <div class="info-value">
          <span :class="['status-badge', getStatusClass(status)]">
            {{ getStatusText(status) }}
          </span>
        </div>
      </div>
      <div class="info-item">
        <div class="info-label">基础分数</div>
        <div class="info-value">{{ baseScore }} 分</div>
      </div>
    </div>
  </div>
</template>
