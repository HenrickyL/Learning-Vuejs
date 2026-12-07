<script setup lang="ts">
  import { ref } from 'vue';
  import TaskForm from './components/TaskForm.vue';
import type {Task} from "./types"

  const message = ref("Task App")
  const tasks = ref<Task[]>([]);

  function addTask(newTask: string){
    tasks.value.push({
      id: crypto.randomUUID(),
      title: newTask,
      done: false
    })
  }
</script>

<template>
  <main class="mx-auto my-4 max-w-200">
    <h1>{{ message }}</h1>
    <TaskForm @add-task="addTask" />
    <h3>There are {{ tasks.length }} tasks</h3>
    
  </main>
</template>
