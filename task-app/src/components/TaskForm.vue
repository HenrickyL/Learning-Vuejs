<script setup lang="ts">
    import { ref } from 'vue';
    const emit = defineEmits<{
        addTask: [newTask: string]
    }>();
    const newTask = ref("")
    const error = ref("")

    function formSubmitted(){
        if(newTask.value.trim()){
            emit("addTask", newTask.value.trim())
            newTask.value = ""
        }else{
            error.value = "Task cannot be empty!"
        }
    }
</script>

<template>
    <form @submit.prevent="formSubmitted">
      <label>
        New Task
        <input name="newTask" 
            v-model="newTask"  
            :aria-invalid="error ? 'true' : undefined"
            aria-describedby="invalid-helper"
            @input="error = ''">
        <small v-if="error" id="invalid-helper">{{ error }}</small>
      </label>
      
      <div class="flex justify-items-end">
        <button>Add</button>
      </div>
    </form>
</template>