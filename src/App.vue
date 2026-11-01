<template>
  <div class="app-container">
    <h2>Botiga de Gadgets</h2>
    <div class="content">
      <CategoryList/>
      <Cart/>
    </div>
  </div>
</template>

<script setup>
import {reactive, provide } from 'vue'
import CategoryList from './components/CategoryList.vue'
import Cart from './components/Cart.vue'

const cart = reactive([])
const products = [
{ name: "Auriculars Wireless 🎧", price: 50 },
{ name: "Smartwatch ⌚", price: 120 },
{ name: "Teclat Mecànic ⌨️", price: 80 },
{ name: "Altaveu Bluetooth 🔊", price: 60 }
]
provide('cart', cart)
provide('products', products)
</script>


<style>
.app-container {
  max-width: 700px;
  margin: 20px auto;
  padding: 15px;
  font-family: Verdana, sans-serif;
  background: #fffbe6;
  border: 2px solid #333;
}

.content {
  display: flex;
  gap: 15px;
}

.category-list {
  flex: 2;
}

.cart {
  flex: 1;
  border: 2px solid #333;
  padding: 10px;
  align-self: flex-start;
}

.product-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #999;
  padding: 8px 0;
}

.price {
  margin-left: 10px;
}

button {
  background: #2563eb;
  color: white;
  border: none;
  padding: 5px 10px;
  cursor: pointer;
}

ul {
  padding-left: 20px;
}
</style>
