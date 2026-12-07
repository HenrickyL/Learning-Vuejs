<script setup lang="ts">
import { ref } from 'vue';

const message = ref("Task App")
</script>

<template>
  <main id="app" class="mx-auto my-4 max-w-200">
    <h1>{{ message }}</h1>

    <form>
      <label>
        New Task
        <input name="newTask">
      </label>
    </form>
  </main>
</template>

<style scoped>
</style>