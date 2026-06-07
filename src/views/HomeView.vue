<template>
  <div class="home">
    <section class="hero">
      <h1>欢迎来到我的官网</h1>
      <p>这是一个用 Vue 3 构建的现代化网站</p >
      <button class="btn" @click="goToProducts">查看产品</button>
    </section>

    <section class="features">
      <div class="feature-card" v-for="feature in features" :key="feature.title">
        <h3>{{ feature.title }}</h3>
        <p>{{ feature.description }}</p >
      </div>
    </section>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router'

//const test=123
const router = useRouter()

const features = [
  { title: '响应式设计', description: '完美适配手机、平板、电脑' },
  { title: '高性能', description: 'Vue 3 带来的极致性能体验' },
  { title: '易于维护', description: '组件化开发，代码清晰' }
]

const goToProducts = () => {
  router.push('/products')
}
</script>

<style scoped>
.home {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
}

.hero {
  text-align: center;
  padding: 4rem 2rem;
  background: linear-gradient(135deg, #42b883 0%, #35495e 100%);
  border-radius: 20px;
  color: white;
  margin-bottom: 3rem;
}

.hero h1 {
  font-size: 3rem;
  margin-bottom: 1rem;
}

.hero p {
  font-size: 1.2rem;
  margin-bottom: 2rem;
}

.btn {
  background: white;
  color: #42b883;
  font-size: 1rem;
  padding: 0.8rem 2rem ;
 
}

.btn:hover {
    background: white;
  transform: translateY(-2px);
}



.features {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 2rem;
}

.feature-card {
  background: #f9f9f9;
  padding: 2rem;
  border-radius: 10px;
  text-align: center;
  transition: transform 0.3s;
}

.feature-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 5px 20px rgba(0,0,0,0.1);
}

.feature-card h3 {
  color: #42b883;
  margin-bottom: 1rem;
}
</style>