
<template>
  <div class="container">
    <div class="card">
      <input v-model="text" placeholder="Новый пост ..." />
      <button class="blue" @click="openModal">Добавить</button>
    </div>

    <div class="card">
      <p>{{ textSample }}</p>
      <div class="actions">
        <button class="blue">Комментарии</button>
        <span>Количество комментариев - 2</span>
        <button class="blue" @click="openModal">Изменить</button>
        <button class="pink">Удалить</button>
      </div>
    </div>

    <div v-if="showModal" class="overlay">
      <div class="modal">
        <textarea v-model="textSample"></textarea>
        <div class="modal-actions">
          <button class="blue" @click="showModal=false">Подтвердить</button>
          <button class="pink" @click="showModal=false">Закрыть</button>
        </div>
      </div>
    </div>

  </div>
</template>

<script setup>
import { ref } from 'vue'

const text = ref('')
const textSample = ref('Сегодня было замечательное предложение пойти поужинать этим вечером...')
const showModal = ref(false)

function openModal() {
  showModal.value = true
}
</script>

<style>
body {
  background:#9bb6c8;
  font-family: Arial;
}

.container {
  width: 650px;
  margin: 40px auto;
}

.card {
  background:#e9e9e9;
  padding:20px;
  border-radius:14px;
  margin-bottom:20px;
  box-shadow:0 3px 6px rgba(0,0,0,0.2);
}

input, textarea {
  width:70%;
  padding:10px;
  border-radius:12px;
  border:1px solid #ccc;
}

button {
  padding:10px 18px;
  border:none;
  border-radius:12px;
  margin-left:10px;
  cursor:pointer;
}

.blue {
  background:#3b6ef6;
  color:white;
}

.pink {
  background:#ff2d7a;
  color:white;
}

.actions {
  display:flex;
  align-items:center;
  justify-content:space-between;
  margin-top:10px;
}

.overlay {
  position:fixed;
  top:0;
  left:0;
  width:100%;
  height:100%;
  background:rgba(0,0,0,0.3);
  display:flex;
  align-items:center;
  justify-content:center;
}

.modal {
  background:#f2f2f2;
  padding:25px;
  border-radius:16px;
  width:500px;
  box-shadow:0 5px 15px rgba(0,0,0,0.3);
}

.modal textarea {
  width:100%;
  height:100px;
}

.modal-actions {
  display:flex;
  justify-content:flex-end;
  margin-top:15px;
}
</style>
