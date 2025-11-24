<script setup lang="ts">
import { defineProps } from 'vue'

interface User {
  firstName: string
  lastName: string
  gender: 'male' | 'female'
  age: number
  position: string
  photo: string
  hobbies: string[]
}

const props = defineProps<{
  user: User
}>()
</script>

<template>
  <div
      class="user-card neon-border"
      :class="{ adult: props.user.age >= 18, minor: props.user.age < 18 }"
  >
    <div class="photo-wrapper">
      <img :src="props.user.photo" alt="Photo" class="photo" />
    </div>

    <div class="info">
      <h3 class="name">
        {{ props.user.firstName }} {{ props.user.lastName }}
      </h3>

      <p class="field"><span>Посада:</span> {{ props.user.position }}</p>
      <p class="field">
        <span>Стать:</span> {{ props.user.gender === 'male' ? 'Чоловік' : 'Жінка' }}
      </p>

      <p v-if="props.user.age >= 18" class="field">
        <span>Вік:</span> {{ props.user.age }}
      </p>

      <div v-if="props.user.hobbies.length" class="hobbies">
        <span>Хобі:</span>
        <ul>
          <li v-for="(hobby, index) in props.user.hobbies" :key="index">
            ✦ {{ hobby }}
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>

<style scoped>
.user-card {
  padding: 20px;
  border-radius: 20px;
  background: rgba(15, 15, 25, 0.85);
  backdrop-filter: blur(8px);
  display: flex;
  gap: 20px;
  color: #e0e0ff;
  transition: 0.3s;
  box-shadow: 0 0 25px rgba(0, 255, 255, 0.15);
}

.user-card:hover {
  transform: translateY(-6px) scale(1.02);
  box-shadow: 0 0 35px rgba(0, 255, 255, 0.35);
}

.neon-border {
  border: 2px solid rgba(0, 255, 255, 0.4);
  box-shadow: inset 0 0 15px rgba(0, 255, 255, 0.3);
}

.photo-wrapper {
  width: 90px;
  height: 90px;
  border-radius: 50%;
  padding: 3px;
  background: linear-gradient(135deg, #00eaff, #8a00ff);
  box-shadow: 0 0 15px #00eaff;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.photo {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  object-fit: cover;
}


.info {
  flex: 1;
}

.name {
  font-size: 1.4em;
  margin: 0 0 10px;
  color: #00eaff;
  text-shadow: 0 0 10px #00eaff;
}

.field span {
  color: #8a00ff;
  font-weight: 600;
}

.field {
  margin: 5px 0;
}

.hobbies ul {
  margin: 8px 0 0;
  padding-left: 18px;
}

.adult {
  border-left: 4px solid #00eaff;
}

.minor {
  border-left: 4px solid #ff8800;
}
</style>
