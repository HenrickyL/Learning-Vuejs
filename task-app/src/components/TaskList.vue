<script lang="ts" setup>
    import type { Task } from '../types';

    const props = defineProps<{
        tasks: Task[]
    }>()

    const emits = defineEmits<{
        toggleDone: [id: string];
        removeTask: [id: string]
    }>()
</script>

<template>
    <TransitionGroup 
        name="list" tag="div" 
        class="'mt-4'"
        enter-active-class="transition-all duration-500 ease-[ease]"
        leave-active-class="transition-all duration-500 ease-[ease]"
        enter-from-class="translate-x-[300px] opacity-0"
        leave-to-class="translate-x-[300px] opacity-0"
        >
    <article 
        class="mb-4 flex items-center justify-between rounded-lg border border-slate-200 bg-white p-4 shadow-sm dark:border-slate-700 dark:bg-slate-800"
        v-for="task in props.tasks" :key="task.id">
            <label class="mb-0 inline-flex cursor-pointer items-center gap-2 font-normal">
                <input
                    class="m-0 size-4 shrink-0 accent-primary focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary" 
                    @input="emits('toggleDone', task.id)" :checked="task.done" type="checkbox">
                <span :class="{'line-through text-slate-400' : task.done}">
                    {{ task.title }}
                </span>
            </label>
            <button @click="emits('removeTask', task.id)"
                type="button"
                class="border border-primary bg-transparent px-3 py-1.5 text-primary
        hover:border-primary-hover hover:bg-transparent hover:text-primary-hover">Remove</button>
    </article>
    </TransitionGroup>
</template>