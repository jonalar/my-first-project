<template>
  <div class="contact">
    <h1>联系我们</h1>
    <form @submit.prevent="handleSubmit">
      <div class="form-group">
        <label>姓名</label>
        <input type="text" v-model="form.name" required>
      </div>
      <div class="form-group">
        <label>邮箱</label>
        <input type="email" v-model="form.email" required>
      </div>
      <div class="form-group">
        <label>留言</label>
        <textarea v-model="form.message" rows="5" required></textarea>
      </div>
      <button type="submit" class="submit-btn">发送留言</button>
    </form>
    <p v-if="submitted" class="success">提交成功！我们会尽快回复您。</p >
  </div>
</template>

<script setup>
import { reactive, ref } from 'vue'

const form = reactive({
  name: '',
  email: '',
  message: ''
})

const submitted = ref(false)

const handleSubmit = () => {
  console.log('提交的表单：', form)
  submitted.value = true
  // 实际项目中这里应该调接口发送数据
  setTimeout(() => {
    submitted.value = false
  }, 3000)
  // 重置表单
  form.name = ''
  form.email = ''
  form.message = ''
}
</script>

<style scoped>
.contact {
  max-width: 600px;
  margin: 0 auto;
  padding: 2rem;
}

.contact h1 {
  text-align: center;
  color: #42b883;
  margin-bottom: 2rem;
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 500;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 0.8rem;
  border: 1px solid #ddd;
  border-radius: 5px;
  font-size: 1rem;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: #42b883;
}

.submit-btn {
  width: 100%;
  padding: 1rem;
  background: #42b883;
  color: white;
  border: none;
  border-radius: 5px;
  font-size: 1rem;
  cursor: pointer;
  transition: background 0.3s;
}

.submit-btn:hover {
  background: #359f6e;
}

.success {
  margin-top: 1rem;
  padding: 1rem;
  background: #d4edda;
  color: #155724;
  border-radius: 5px;
  text-align: center;
}
</style>