<script setup>
import { ref } from 'vue'

const emit = defineEmits(['submit'])

const selfScore = ref('')
const feedback = ref('')
const isSubmitted = ref(false)

const handleSubmit = () => {
  if (!selfScore.value || parseInt(selfScore.value) < 0 || parseInt(selfScore.value) > 100) {
    alert('请输入有效的自评分数（0-100）')
    return
  }
  
  emit('submit', {
    score: selfScore.value,
    feedback: feedback.value
  })
  
  isSubmitted.value = true
}

const handleReset = () => {
  selfScore.value = ''
  feedback.value = ''
  isSubmitted.value = false
  emit('submit', { score: null, feedback: '' })
}
</script>

<template>
  <div class="card">
    <h2 class="card-title">实验自评交互</h2>
    
    <div v-if="!isSubmitted">
      <div class="form-group">
        <label class="form-label">自评分（0-100）</label>
        <input 
          v-model="selfScore"
          type="number"
          min="0"
          max="100"
          class="form-input"
          placeholder="请输入您的自评分数"
        />
      </div>
      
      <div class="form-group">
        <label class="form-label">实验心得</label>
        <textarea 
          v-model="feedback"
          class="form-textarea"
          placeholder="请分享您完成本次实验的心得体会..."
        ></textarea>
      </div>
      
      <button class="btn" @click="handleSubmit">提交评价</button>
    </div>
    
    <div v-else>
      <div class="score-display">
        <span class="score-label">已提交自评分数：</span>
        <span class="score-value">{{ selfScore }} 分</span>
      </div>
      <div v-if="feedback" class="feedback-content">
        <div class="feedback-title">提交的心得：</div>
        <div class="feedback-text">{{ feedback }}</div>
      </div>
      <button class="btn" @click="handleReset" style="margin-top: 20px;">重新提交</button>
    </div>
  </div>
</template>
