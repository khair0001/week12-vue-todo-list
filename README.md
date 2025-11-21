# Assignment: Vue.js – Simple To-Do List
## Identitas
- Nama : **Ahmad Muslihul Khair**
- NIM : **F1D02310001**
---
## Deskripsi Tugas
Pada tugas ini saya membuat aplikasi To-Do List sederhana menggunakan Vue.js.
Aplikasi memiliki fitur:
- Menambah tugas
- Menghapus tugas
- Menampilkan pesan saat daftar kosong
- Menggunakan reaktifitas dengan `ref()`

---

## Hasil
### 1. Screenshot Hasil Program
- app.vue
<img width="1510" height="2192" alt="app" src="https://github.com/user-attachments/assets/5590b876-6e93-4b47-92f9-379579d396d3" />

- jumlah.vue
<img width="834" height="862" alt="jumlah" src="https://github.com/user-attachments/assets/d7d6f41a-b68c-4f3d-9077-3772b476d4d0" />

- judul.vue
<img width="880" height="748" alt="judul" src="https://github.com/user-attachments/assets/4b184a5f-817c-41c1-a08c-2add67922ea4" />


- ketika tidak ada tugas
<img width="764" height="487" alt="Screenshot 2025-11-21 234233" src="https://github.com/user-attachments/assets/a5533334-d921-4642-986d-dfa93be260f2" />

- menambahkan tugas
<img width="772" height="601" alt="Screenshot 2025-11-21 234355" src="https://github.com/user-attachments/assets/d0def3e3-20be-46d3-8e5c-9acbd2591361" />

- ketika menghapus
<img width="764" height="524" alt="Screenshot 2025-11-21 234402" src="https://github.com/user-attachments/assets/4234f4c2-e6b1-46a8-a952-99a86da359c8" />


### 2. Penjelasan Singkat

- task
``` javascript
const newTask = ref(""); // buat nyimpen textnya input yang nanti di tulis
const tasks = ref([]); // buat nyimpan tugasnya ke dalam array secara berurutan
```

- addtask() - nambahin tugas
``` javascript 
const addTask = () => {
  if (newTask.value.trim() !== "") { // necek newtask kosong atau ndak
    tasks.value.push(newTask.value.trim()); // tambahin newtask ke array task
    newTask.value = ""; // kosongin isi dari newtask
  }
};

<form @submit.prevent="addTask"> // agar halaman tidak terrefrest
```

- v-for - nampilin data
``` javascript
<li v-for="(task, index) in tasks" :key="index" class="task-item"> 
// agar li ngikutin jumlah tasknya
  <span class="task-text">{{ task }}</span>
  // nampilin isi task
  <button @click="deleteTask(index)" class="btn-delete">Hapus</button>
</li>
```

- deletetask() - hapus task
``` javascript
const deleteTask = (index) => {
  tasks.value.splice(index, 1); // nerima posisi index dari buttondelete, kemudian menghapus data yang berada di index tersebtu
};

<button @click="deleteTask(index)" class="btn-delete">Hapus</button>
```

- props buat hitung jumlah task (nyoba doang pak)
``` javascript
defineProps({
  count: {
    type: Number,
    required: true
  }
}) // nerima data dari app.js


<jumlah :count="tasks.length" /> // buat hitung jumlah task dalam array
```

- import
``` javascript
import { ref } from "vue";  // buat state reactive
import judul from "./components/judul.vue";
import jumlah from "./components/jumlah.vue"; // untuk mengambil komponen
```
---
