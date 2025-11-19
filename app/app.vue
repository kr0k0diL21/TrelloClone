<script setup lang="ts">
import TrelloBoard from './components/TrelloBoard.vue';
</script>

<template>
  <div class="p-8 min-h-screen bg-teal-600 overflow-auto">
    <h1 class="text-4xl text-white flex item center mb-10">
      <img
        width="50"
        class="mr-5"
        src="./icons/task-svgrepo-com.svg"
        alt="Vue School"
      />
      Trello Board
    </h1>

    <TrelloBoard />
  </div>
</template>

