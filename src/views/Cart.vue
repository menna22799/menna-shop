<script setup>
import { reactive, computed } from 'vue'

const cart = reactive(JSON.parse(localStorage.getItem("cart") || "[]"))

const increase = (item) => { item.qty++; save() }
const decrease = (item) => { if(item.qty > 1) item.qty--; save() }
const removeItem = (id) => {
  const idx = cart.findIndex(i => i.id === id)
  if (idx > -1) cart.splice(idx, 1)
  save()
}
const total = computed(() => cart.reduce((sum, i) => sum + i.price * i.qty, 0))

const save = () => localStorage.setItem("cart", JSON.stringify(cart))
</script>

<template>
  <div class="container mt-4">
    <h2>Your Cart</h2>
    <table class="table table-striped">
      <thead>
        <tr><th>Product</th><th>Price</th><th>Quantity</th><th>Action</th></tr>
      </thead>
      <tbody>
        <tr v-for="item in cart" :key="item.id">
          <td>{{ item.title }}</td>
          <td>${{ item.price }}</td>
          <td>
            <button class="btn btn-sm btn-secondary" @click="decrease(item)">-</button>
            <span class="mx-2">{{ item.qty }}</span>
            <button class="btn btn-sm btn-secondary" @click="increase(item)">+</button>
          </td>
          <td><button class="btn btn-danger btn-sm" @click="removeItem(item.id)">Remove</button></td>
        </tr>
      </tbody>
    </table>
    <h4 class="mt-3">Total: ${{ total }}</h4>
  </div>
</template>
