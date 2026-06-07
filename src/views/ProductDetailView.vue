<template>
  <div class="product-detail">
    <button @click="goBack" class="back-btn">← 返回产品列表</button>
    <div v-if="product">
      <div class="detail-icon">{{ product.icon }}</div>
      <h1>{{ product.name }}</h1>
      <p class="desc">{{ product.description }}</p >
      <p class="detail-text">{{ product.details }}</p >
      <span class="price">{{ product.price }}</span>
    </div>
    <div v-else class="loading">加载中...</div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import axios from 'axios'

const route = useRoute()
const router = useRouter()
const product = ref(null)

const goBack = () => {
  router.push('/products')
}

onMounted(async () => {
  try {
    const id = route.params.id
    const res = await axios.get(`http://localhost:3000/products/${id}`)
    product.value = res.data
  } catch (error) {
    console.error('获取产品详情失败', error)
  }
})
</script>

<style scoped>
.product-detail {
  max-width: 800px;
  margin: 2rem auto;
  padding: 2rem;
  text-align: center;
}
.back-btn {
  background: none;
  border: none;
  color: #42b883;
  cursor: pointer;
  font-size: 1rem;
  margin-bottom: 2rem;
}
.detail-icon {
  font-size: 5rem;
  margin-bottom: 1rem;
}
.desc {
  color: #666;
  margin: 1rem 0;
}
.detail-text {
  background: #f9f9f9;
  padding: 1rem;
  border-radius: 8px;
  margin: 1rem 0;
}
.price {
  display: inline-block;
  padding: 0.5rem 1.5rem;
  background: #42b883;
  color: white;
  border-radius: 30px;
}
</style>