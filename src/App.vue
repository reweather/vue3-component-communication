<script setup>
import { ref, computed } from 'vue'
import StudentInfo from './components/StudentInfo.vue'
import ScoreInput from './components/ScoreInput.vue'

const student = ref({
  name: '章周洲',
  studentId: '202340550322',
  major: '计算机科学与技术（互联网+）',
  className: '互联网24-3',
  status: 'completed',
  baseScore: 85
})

const selfScore = ref('')
const feedback = ref('')
const submittedScore = ref(null)
const submittedFeedback = ref('')

const handleSubmit = (data) => {
  submittedScore.value = data.score
  submittedFeedback.value = data.feedback
}

const finalScore = computed(() => {
  const base = student.value.baseScore
  const self = parseInt(submittedScore.value) || 0
  return Math.round((base * 0.7) + (self * 0.3))
})
</script>

<template>
  <div class="container">
    <header class="header">
      <h1>{{ student.name }} 的 Vue3 组件化实验报告</h1>
      <p>自定义组件与组件之间传值</p>
    </header>

    <StudentInfo 
      :name="student.name"
      :studentId="student.studentId"
      :major="student.major"
      :className="student.className"
      :status="student.status"
      :baseScore="student.baseScore"
    />

    <ScoreInput @submit="handleSubmit" />

    <div v-if="submittedScore !== null" class="card">
      <h2 class="card-title">评分结果展示</h2>
      <div class="score-display">
        <span class="score-label">综合成绩：</span>
        <span class="score-value">{{ finalScore }} 分</span>
      </div>
      <div v-if="submittedFeedback" class="feedback-content">
        <div class="feedback-title">实验心得：</div>
        <div class="feedback-text">{{ submittedFeedback }}</div>
      </div>
    </div>
  </div>
</template>
