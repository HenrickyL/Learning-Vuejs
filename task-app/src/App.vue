<script setup lang="ts">
  import { ref } from 'vue';
  import TaskForm from './components/TaskForm.vue';
  import type {Task} from "./types"
  import TaskList from './components/TaskList.vue';

  const message = ref("Task App")
  const tasks = ref<Task[]>([]);

  function addTask(newTask: string){
    tasks.value.push({
      id: crypto.randomUUID(),
      title: newTask,
      done: false
    })
  }
  function toggleDone(id: string){
    const task = tasks.value.find(x=>x.id === id);
    if(task){
      task.done = !task.done
    }
  }
</script>

<template>
  <main class="mx-auto my-4 max-w-200">
    <h1>{{ message }}</h1>
    <TaskForm @add-task="addTask" />
    <h3 v-if="!tasks.length">Add a task to get started.</h3>
    <h3 v-else> {{ tasks.filter(x=>x.done).length }} / {{ tasks.length }} tasks completed</h3>

    <TaskList :tasks @toggle-done="toggleDone"/>
  </main>
</template>
