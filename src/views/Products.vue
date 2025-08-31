<script setup>
import { ref, watch, onMounted } from 'vue'

const products = ref([])
const search = ref('')
const filteredProducts = ref([])
const cart = ref(JSON.parse(localStorage.getItem('cart')) || [])

onMounted(async () => {
  const res = await fetch('https://fakestoreapi.com/products')
  products.value = await res.json()
  filteredProducts.value = products.value
})

watch(search, (newVal) => {
  filteredProducts.value = products.value.filter(p =>
    p.title.toLowerCase().includes(newVal.toLowerCase())
  )
})

function addToCart(product) {
  const existing = cart.value.find(item => item.id === product.id)
  if (existing) {
    existing.quantity++
  } else {
    cart.value.push({ ...product, quantity: 1 })
  }
  localStorage.setItem('cart', JSON.stringify(cart.value))
}
</script>

<template>
  <div class="container mt-4">
    <input v-model="search" type="text" class="form-control mb-3" placeholder="Search products..." />

    <div class="row">
      <div v-for="product in filteredProducts" :key="product.id" class="col-md-4 mb-3">
        <div class="card h-100">
          <img :src="product.image" class="card-img-top" style="height:200px; object-fit:contain;" />
          <div class="card-body">
            <h5 class="card-title">{{ product.title }}</h5>
            <p class="card-text">$ {{ product.price }}</p>
            <button @click="addToCart(product)" class="btn btn-primary">Add to Cart</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
