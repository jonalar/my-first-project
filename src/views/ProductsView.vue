<template>
  <div class="products">
    <h1>产品中心</h1>
    <button @click="showOnlyFree = !showOnlyFree" class="filter-btn">
      {{ showOnlyFree ? '显示全部产品' : '只看免费产品' }}
    </button>
    <div class="product-grid">
      <div class="product-card" v-for="product in filteredProducts" :key="product.id">
        <div class="product-icon">{{ product.icon }}</div>
        <h3>{{ product.name }}</h3>
        <p>{{ product.description }}</p >
        <span class="price">{{ product.price }}</span>
        <button @click="goToDetail(product.id)" class="detail-btn">查看详情</button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRouter } from 'vue-router'
import axios from 'axios'

const products = ref([])
const showOnlyFree = ref(false)
const router = useRouter()

const filteredProducts = computed(() => {
  if (showOnlyFree.value) {
    return products.value.filter(p => p.price === '免费')
  }
  return products.value
})

const goToDetail = (id) => {
  router.push(`/product/${id}`)
}

onMounted(async () => {
  try {
    const res = await axios.get('http://localhost:3000/products')
    products.value = res.data
  } catch (error) {
    console.error('获取产品列表失败', error)
  }
})
</script>


<style scoped>
/* 保留原有样式，可略作调整 */
.products { max-width: 1200px; margin: 0 auto; padding: 2rem; }
.products h1 { text-align: center; color: #42b883; margin-bottom: 1rem; }
button { 
  display: block; 
  margin: 0 auto 2rem auto; 
  padding: 0.5rem 1rem; 
  background: #42b883; 
  color: white; 
  border: none; 
  border-radius: 20px; 
  cursor: pointer; 
}
.product-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 2rem; }
.product-card { background: white; border-radius: 10px; padding: 2rem; text-align: center; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
.product-icon { font-size: 3rem; margin-bottom: 1rem; }
.price { display: inline-block; margin-top: 1rem; padding: 0.5rem 1rem; background: #42b883; color: white; border-radius: 50px; }

/* 保留原有样式，添加下方新样式 */
.filter-btn, .detail-btn {
  background: #42b883;
  color: white;
  border: none;
  border-radius: 20px;
  padding: 0.5rem 1rem;
  cursor: pointer;
  margin: 0.5rem;
}
.detail-btn {
  background: #35495e;
  margin-top: 1rem;
}
.product-card {
  transition: transform 0.2s;
}
.product-card:hover {
  transform: translateY(-5px);
}
</style>