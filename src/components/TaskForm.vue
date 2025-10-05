<script setup lang="ts">
import { ref } from 'vue'

const emit = defineEmits<{
  addTask: [newTask: string]
}>()

const newTask = ref('')
const error = ref('')

function formSubmitted() {
  if (newTask.value.trim()) {
    emit('addTask', newTask.value.trim())
    newTask.value = ''
  } else {
    error.value = 'Please enter a task'
  }
}
</script>

<template>
  <form @submit.prevent="formSubmitted">
    <label>
      New Task
      <input
        v-model="newTask"
        @input="error = ''"
        name="newTask"
        type="text"
        :aria-invalid="!!error"
      />
      <small v-if="error" id="invalid-helper">{{ error }}</small>
    </label>
    <div class="button-container">
      <button>Add Task</button>
    </div>
  </form>
</template>

<style scoped>
.button-container {
  display: flex;
  justify-content: end;
}
</style>
