<!-- nyoba doang -->
<script setup>
defineProps({
  count: {
    type: Number,
    required: true
  }
})
</script>

<template>
  <div class="jumlah-tugas">
    <p>jumlahnya : {{ count }}</p>
  </div>
</template>

<style scoped>
.jumlah-tugas {
  color: #555;
  margin-top: 20px;
  text-align: center;
}
</style>