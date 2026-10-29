<script setup>
    import { inject, computed } from 'vue'

    const cart = inject('cart')

    const total = computed(() => {
       cart.reduce((sum, p) => sum + p.price, 0)
    })


</script>

<template> 

    < class="cart">
        <h2>Carret</h2>
        
        <div class="cart-items">
            <ul>
                <li v-for="(item, index) in cart" :key="index"> {{ item.name }} - ${{ item.price }}€
                </li>
            </ul>
            
    </div>

</template>
