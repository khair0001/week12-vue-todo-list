<script setup>
defineProps({
  text: {
    type: String,
    default: "Tugas Week 12 - vue.js"
  }
})
</script>

<template>
  <h1 class="judul">{{ text }}</h1>
</template>

<style scoped>
.judul {
  font-size: 24px;
  font-weight: 600;
  color: #161010;
  margin-bottom: 30px;
  text-align: center;
}
</style>