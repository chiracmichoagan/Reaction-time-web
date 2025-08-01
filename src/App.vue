<template>
  <h1 class="text-center font-bold text-3xl mt-5 text-gray-500">Application de minuterie de réaction</h1>
  <button 
    @click="start" 
    class="bg-gray-200 hover:bg-gray-300 block my-4 mx-auto outline-none disabled:opacity-50 hover:disabled:cursor-not-allowed px-4 py-3 shadow-lg shadow-gray-400" 
    :disabled="isPlaying"
  >
   Commencer le jeu
  </button>
  <Block  class="mt-5" v-if="isPlaying" :delay="delay" @end="endGame" />
  <Results class="mt-5" v-if="showResult" :score="score" />
</template>

<script setup>
import { ref } from 'vue'
import Block from "./components/Block.vue"
import Results from "./components/Results.vue"

// Variables réactives
const isPlaying = ref(false)
const delay = ref(null)
const score = ref(null)
const showResult = ref(false)

// Méthodes
const start = () => {
  delay.value = 2000 + Math.random() * 5000
  isPlaying.value = true
  showResult.value = false
}

const endGame = (reactionTime) => {
  score.value = reactionTime
  isPlaying.value = false
  showResult.value = true
}
</script>