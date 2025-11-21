<script setup>
import { ref } from "vue";
import judul from "./components/judul.vue";
import jumlah from "./components/jumlah.vue";

const newTask = ref("");
const tasks = ref([]);

const addTask = () => {
  if (newTask.value.trim() !== "") {
    tasks.value.push(newTask.value.trim());
    newTask.value = "";
  }
};

const deleteTask = (index) => {
  tasks.value.splice(index, 1);
};
</script>

<template>
  <div id="app">
    <div class="container">
      <judul />

      <form @submit.prevent="addTask" class="input-section">
        <input
          v-model="newTask"
          type="text"
          placeholder="Tulis sini bro"
          class="task-input"
        />

        <button type="submit" class="tambah-button">Tambah</button>
      </form>

      <p v-if="tasks.length === 0" class="pesan-kosong">Tidak ada tugas</p>

      <ul v-else class="task-list">
        <li v-for="(task, index) in tasks" :key="index" class="task-item">
          <span class="task-text">{{ task }}</span>
          <button @click="deleteTask(index)" class="btn-delete">Hapus</button>
        </li>
      </ul>

      <jumlah :count="tasks.length" />
      
    </div>
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

#app {
  min-height: 100vh;
  background-color: #f5f5f5;
  padding: 40px 20px;
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}

.container {
  max-width: 600px;
  margin: 0 auto;
  background: white;
  padding: 40px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.input-section {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
}

.task-input {
  flex: 1;
  padding: 12px 16px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 15px;
  outline: none;
  transition: border-color 0.2s;
}

.task-input:focus {
  border-color: #333;
}

.tambah-button {
  padding: 12px 24px;
  background-color: #333;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 15px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.tambah-button:hover {
  background-color: #555;
}

.pesan-kosong {
  text-align: center;
  color: #999;
  padding: 40px 0;
  font-size: 15px;
}

.task-list {
  list-style: none;
}

.task-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px;
  border-bottom: 1px solid #f0f0f0;
  transition: background-color 0.2s;
}

.task-item:hover {
  background-color: #fafafa;
}

.task-text {
  color: #333;
  font-size: 15px;
}

.btn-delete {
  padding: 8px 16px;
  background-color: #f44336;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 13px;
  cursor: pointer;
  transition: background-color 0.2s, transform 0.1s;
}

.btn-delete:hover {
  background-color: #d32f2f;
}
</style>
