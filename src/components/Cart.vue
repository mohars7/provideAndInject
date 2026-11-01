<script setup>
import { inject, computed } from 'vue'
import CartItem from './CartItem.vue'

const cart = inject('cart')

const total = computed(() => {
  return cart.reduce((sum, p) => sum + p.price, 0)
})

const totalItems = computed(() => cart.length)

function emptyCart() {
  cart.splice(0, cart.length)
}
</script>

<template>
  <div class="cart">
    <h2>Carret</h2>

    <p>Total d'articles: {{ totalItems }}</p>

    <ul>
      <CartItem v-for="(item, index) in cart" :key="index" :item="item" />
    </ul>

    <p><strong>Total: {{ total }}€</strong></p>

    <button @click="emptyCart">🗑️ Buida carret</button>
  </div>
</template>