<script setup lang="ts">
  import { computed, ref } from 'vue';
  import TaskForm from './components/TaskForm.vue';
  import type {Task, TaskFilter} from "./types"
  import TaskList from './components/TaskList.vue';
import FilterButton from './components/FilterButton.vue';

  const message = ref("Task App")
  const tasks = ref<Task[]>([]);
  const activeFilter = ref<TaskFilter>('all')


  const totalDone =  computed(()=>tasks.value.reduce((total, task)=>task.done ? total+1 :total , 0))
  function addTask(newTask: string){
    tasks.value.push({
      id: crypto.randomUUID(),
      title: newTask,
      done: false
    })
  }


  const filteredTask = computed(()=>{
    switch(activeFilter.value){
      case 'done':
        return tasks.value.filter(x=>x.done)
      case 'todo':
        return tasks.value.filter(x=>!x.done)
      default:
        return tasks.value;
    }
  })

  function toggleDone(id: string){
    const task = tasks.value.find(x=>x.id === id);
    if(task){
      task.done = !task.done
    }
  }
   function setFilter(filter: TaskFilter){
    activeFilter.value = filter;
  }

  function removeTask(id: string){
    const index = tasks.value.findIndex(x=>x.id === id);
    if(index !== -1){
      tasks.value.splice(index, 1)
    }
  }
</script>

<template>
  <main class="mx-auto my-4 max-w-200">
    <h1>{{ message }}</h1>
    <TaskForm @add-task="addTask" />
    <div class="flex justify-between">
      <h3 v-if="!tasks.length">Add a task to get started.</h3>
      <h3 v-else> {{ totalDone }} / {{ tasks.length }} tasks completed</h3>
      <div v-if="tasks.length" class="flex gap-1">
          <FilterButton :currentFilter="activeFilter" filter="all" @set-filter="setFilter"/>
          <FilterButton :currentFilter="activeFilter" filter="todo" @set-filter="setFilter"/>
          <FilterButton :currentFilter="activeFilter" filter="done" @set-filter="setFilter"/>
      </div>
    </div>

    <TaskList :tasks="filteredTask" @toggle-done="toggleDone" @remove-task="removeTask"/>
  </main>
</template>
