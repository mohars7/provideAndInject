<template>
  <li>{{ item.name }} - {{ item.price }}€</li>
</template>

<script setup>
defineProps(['item'])
</script>