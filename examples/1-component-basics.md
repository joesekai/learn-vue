# Component Basics: Vue 2 vs Vue 3

## 1. Component Definition & Initialization

### Vue 2
```javascript
// main.js
import Vue from 'vue'
import App from './App.vue'

new Vue({
  render: h => h(App),
}).$mount('#app')
```

### Vue 3
```javascript
// main.js
import { createApp } from 'vue'
import App from './App.vue'

createApp(App).mount('#app')
```

---

## 2. Options API (Supported in Both)

### Vue 2
```vue
<template>
  <div>
    <h1>{{ title }}</h1>
    <p>Count: {{ count }}</p>
    <button @click="increment">Increment</button>
    <p>Double: {{ doubleCount }}</p>
  </div>
</template>

<script>
export default {
  name: 'Counter',
  data() {
    return {
      title: 'Vue 2 Counter',
      count: 0
    }
  },
  computed: {
    doubleCount() {
      return this.count * 2
    }
  },
  methods: {
    increment() {
      this.count++
    }
  },
  mounted() {
    console.log('Component mounted')
  },
  beforeDestroy() {
    console.log('Component about to be destroyed')
  }
}
</script>
```

### Vue 3 (Options API - Still Supported)
```vue
<template>
  <div>
    <h1>{{ title }}</h1>
    <p>Count: {{ count }}</p>
    <button @click="increment">Increment</button>
    <p>Double: {{ doubleCount }}</p>
  </div>
</template>

<script>
export default {
  name: 'Counter',
  data() {
    return {
      title: 'Vue 3 Counter',
      count: 0
    }
  },
  computed: {
    doubleCount() {
      return this.count * 2
    }
  },
  methods: {
    increment() {
      this.count++
    }
  },
  mounted() {
    console.log('Component mounted')
  },
  beforeUnmount() {  // ⚠️ Renamed from beforeDestroy
    console.log('Component about to be unmounted')
  },
  unmounted() {  // ⚠️ Renamed from destroyed
    console.log('Component unmounted')
  }
}
</script>
```

---

## 3. Composition API (Vue 3 Only)

### Vue 3 - Composition API
```vue
<template>
  <div>
    <h1>{{ title }}</h1>
    <p>Count: {{ count }}</p>
    <button @click="increment">Increment</button>
    <p>Double: {{ doubleCount }}</p>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount, onUnmounted } from 'vue'

// Reactive state
const title = ref('Vue 3 Counter with Composition API')
const count = ref(0)

// Computed property
const doubleCount = computed(() => count.value * 2)

// Method
const increment = () => {
  count.value++
}

// Lifecycle hooks
onMounted(() => {
  console.log('Component mounted')
})

onBeforeUnmount(() => {
  console.log('Component about to be unmounted')
})

onUnmounted(() => {
  console.log('Component unmounted')
})
</script>
```

**Key Benefits of Composition API:**
- Better code organization by feature
- Easier to extract and reuse logic
- Better TypeScript inference
- No `this` binding issues
