<script setup lang="ts">
import { ref, computed } from 'vue'
import UserCard from './UserCard.vue'

interface User {
  firstName: string
  lastName: string
  gender: 'male' | 'female'
  age: number
  position: string
  photo: string
  hobbies: string[]
}

const users = ref<User[]>([
  {
    firstName: 'Олег',
    lastName: 'Коваль',
    gender: 'male',
    age: 25,
    position: 'Розробник',
    photo: 'https://randomuser.me/api/portraits/men/32.jpg',
    hobbies: ['Футбол', 'Читання', 'Програмування']
  },
  {
    firstName: 'Анна',
    lastName: 'Шевченко',
    gender: 'female',
    age: 17,
    position: 'Дизайнер',
    photo: 'https://randomuser.me/api/portraits/women/44.jpg',
    hobbies: ['Малювання', 'Йога']
  },
  {
    firstName: 'Максим',
    lastName: 'Петренко',
    gender: 'male',
    age: 30,
    position: 'Менеджер',
    photo: 'https://randomuser.me/api/portraits/men/45.jpg',
    hobbies: ['Подорожі', 'Фотографія']
  },
  {
    firstName: 'Софія',
    lastName: 'Бойко',
    gender: 'female',
    age: 22,
    position: 'Тестувальник',
    photo: 'https://randomuser.me/api/portraits/women/68.jpg',
    hobbies: ['Танці', 'Кулінарія', 'Кіно']
  },
  {
    firstName: 'Іван',
    lastName: 'Кравець',
    gender: 'male',
    age: 19,
    position: 'Студент',
    photo: 'https://randomuser.me/api/portraits/men/12.jpg',
    hobbies: ['Геймінг', 'Музика']
  },
  {
    firstName: 'Марія',
    lastName: 'Лисенко',
    gender: 'female',
    age: 28,
    position: 'HR',
    photo: 'https://randomuser.me/api/portraits/women/23.jpg',
    hobbies: ['Читання', 'Волонтерство']
  },
  {
    firstName: 'Дмитро',
    lastName: 'Савченко',
    gender: 'male',
    age: 35,
    position: 'Архітектор',
    photo: 'https://randomuser.me/api/portraits/men/56.jpg',
    hobbies: ['Архітектура', 'Велосипед']
  },
  {
    firstName: 'Олена',
    lastName: 'Мельник',
    gender: 'female',
    age: 16,
    position: 'Школярка',
    photo: 'https://randomuser.me/api/portraits/women/90.jpg',
    hobbies: ['Малювання', 'Танці']
  },
  {
    firstName: 'Павло',
    lastName: 'Ткач',
    gender: 'male',
    age: 40,
    position: 'Директор',
    photo: 'https://randomuser.me/api/portraits/men/78.jpg',
    hobbies: ['Гольф', 'Бізнес']
  },
  {
    firstName: 'Юлія',
    lastName: 'Гончар',
    gender: 'female',
    age: 27,
    position: 'Маркетолог',
    photo: 'https://randomuser.me/api/portraits/women/55.jpg',
    hobbies: ['Соціальні мережі', 'Подкасти']
  }
])

const filter = ref<'all' | 'male' | 'female'>('all')

const filteredUsers = computed(() => {
  if (filter.value === 'all') return users.value
  return users.value.filter(u => u.gender === filter.value)
})
</script>

<template>
  <div class="users-container">

    <h1 class="title">👾 USER DIRECTORY — CYBER EDITION</h1>

    <div class="toolbar">
      <button @click="filter = 'all'" :class="{ active: filter === 'all' }">Всі</button>
      <button @click="filter = 'male'" :class="{ active: filter === 'male' }">Чоловіки</button>
      <button @click="filter = 'female'" :class="{ active: filter === 'female' }">Жінки</button>
    </div>

    <div class="grid">
      <UserCard
          v-for="user in filteredUsers"
          :key="user.firstName + user.lastName"
          :user="user"
      />
    </div>

    <p v-if="filteredUsers.length === 0" class="empty">Список порожній</p>
  </div>
</template>

<style scoped>
.users-container {
  padding: 30px;
  max-width: 1500px;
  margin: 0 auto;
  text-align: center;
  color: #d9e2ff;
}

.title {
  font-size: 2.4em;
  margin-bottom: 25px;
  color: #00eaff;
  text-shadow: 0 0 18px #00eaff;
  font-family: 'Orbitron', sans-serif;
}

.toolbar {
  display: flex;
  justify-content: center;
  gap: 14px;
  margin-bottom: 40px;
}

.toolbar button {
  padding: 12px 24px;
  font-size: 1em;
  border-radius: 10px;
  border: 2px solid #00eaff;
  background: transparent;
  cursor: pointer;
  font-weight: 600;
  color: #00eaff;
  transition: 0.3s;
  text-shadow: 0 0 10px #00eaff;
}

.toolbar button:hover {
  background: #00eaff;
  color: #0b0b20;
  box-shadow: 0 0 20px #00eaff;
}

.toolbar button.active {
  background: #00eaff;
  color: #0b0b20;
  box-shadow: 0 0 25px #00eaff;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(330px, 1fr));
  gap: 28px;
}

.empty {
  margin-top: 40px;
  font-size: 1.6em;
  color: #888;
}
</style>
