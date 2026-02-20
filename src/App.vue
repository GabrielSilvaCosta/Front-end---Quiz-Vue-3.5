<script setup>
import { ref } from 'vue'
import QuizScreen from './components/QuizScreen.vue'

const darkMode = ref(false)
</script>

<template>
  <QuizScreen v-model:dark-mode="darkMode" />
</template>
