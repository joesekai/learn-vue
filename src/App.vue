<script setup lang="ts">
import { computed, ref } from 'vue'

import TaskForm from './components/TaskForm.vue'
import TaskList from './components/TaskList.vue'
import FilterButton from './components/FilterButton.vue'

import type { Task, TaskFilter } from './types'

const message = ref<string>('Tasks App')
const tasks = ref<Task[]>([])
const filter = ref<TaskFilter>('all')

const totalDone = computed(() => tasks.value.filter((task) => task.done).length)

const filteredTasks = computed(() => {
  switch (filter.value) {
    case 'all':
      return tasks.value
    case 'done':
      return tasks.value.filter((task) => task.done)
    case 'pending':
      return tasks.value.filter((task) => !task.done)
  }
})

function addTask(newTask: string) {
  tasks.value.push({
    id: crypto.randomUUID(),
    title: newTask,
    done: false,
  })
}

function toggleDone(id: string) {
  const task = tasks.value.find((task) => task.id === id)
  if (task) {
    task.done = !task.done
  }
}

function deleteTask(id: string) {
  const taskIndex = tasks.value.findIndex((task) => task.id === id)
  if (taskIndex !== -1) {
    tasks.value.splice(taskIndex, 1)
  }
}

function setFilter(value: TaskFilter) {
  filter.value = value
}
</script>

<template>
  <main>
    <h1>{{ message }}</h1>
    <TaskForm @add-task="addTask" />
    <h3 v-if="!tasks.length">Add a task to get started.</h3>
    <h3 v-else>{{ totalDone }} / {{ tasks.length }} tasks completed.</h3>
    <div v-if="tasks.length" class="button-container">
      <FilterButton :currentFilter="filter" filter="all" @set-filter="setFilter" />
      <FilterButton :currentFilter="filter" filter="done" @set-filter="setFilter" />
      <FilterButton :currentFilter="filter" filter="pending" @set-filter="setFilter" />
    </div>
    <TaskList :tasks="filteredTasks" @toggle-done="toggleDone" @delete-task="deleteTask" />
  </main>
</template>

<style scoped>
main {
  max-width: 800px;
  margin: 1rem auto;
}

.button-container {
  display: flex;
  justify-content: end;
  gap: 0.5rem;
}
</style>
