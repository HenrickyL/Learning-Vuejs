<script lang="ts" setup>
import type { TaskFilter } from '../types';

    const props = defineProps<{
        filter: TaskFilter;
        currentFilter:TaskFilter

    }>()
    const emits = defineEmits<{
        setFilter: [filter: TaskFilter]
    }>()
</script>

<template>
    <button 
        @click="emits('setFilter', props.filter)"
        class="rounded-md uppercase px-3 py-1.5 text-sm font-medium transition-colors
                  focus-visible:ring-2 focus-visible:ring-primary/40 focus-visible:outline-none"
        :class="props.filter === props.currentFilter
            ? 'bg-white text-primary shadow-sm hover:bg-white dark:bg-slate-700 dark:text-white dark:hover:bg-slate-700'
            : 'bg-transparent text-slate-600 hover:bg-white/70 hover:text-slate-900 dark:text-slate-300 dark:hover:bg-slate-700/70'"
        
    >{{ props.filter }}</button>
</template>
