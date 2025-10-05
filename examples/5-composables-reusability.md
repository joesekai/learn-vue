# Composables: Code Reusability in Vue 3

Composables are reusable functions that leverage Vue's Composition API. They're similar to React Hooks and allow you to extract and reuse stateful logic.

## 1. Basic Composable - Counter

```javascript
// composables/useCounter.js
import { ref, computed } from 'vue'

export function useCounter(initialValue = 0) {
  const count = ref(initialValue)
  const double = computed(() => count.value * 2)
  
  const increment = () => count.value++
  const decrement = () => count.value--
  const reset = () => count.value = initialValue
  
  return {
    count,
    double,
    increment,
    decrement,
    reset
  }
}
```

**Usage:**
```vue
<template>
  <div>
    <p>Count: {{ count }}</p>
    <p>Double: {{ double }}</p>
    <button @click="increment">+</button>
    <button @click="decrement">-</button>
    <button @click="reset">Reset</button>
  </div>
</template>

<script setup>
import { useCounter } from './composables/useCounter'

const { count, double, increment, decrement, reset } = useCounter(10)
</script>
```

---

## 2. Mouse Position Tracker

```javascript
// composables/useMouse.js
import { ref, onMounted, onUnmounted } from 'vue'

export function useMouse() {
  const x = ref(0)
  const y = ref(0)
  
  const update = (event) => {
    x.value = event.pageX
    y.value = event.pageY
  }
  
  onMounted(() => {
    window.addEventListener('mousemove', update)
  })
  
  onUnmounted(() => {
    window.removeEventListener('mousemove', update)
  })
  
  return { x, y }
}
```

**Usage:**
```vue
<template>
  <div>
    <p>Mouse position: {{ x }}, {{ y }}</p>
  </div>
</template>

<script setup>
import { useMouse } from './composables/useMouse'

const { x, y } = useMouse()
</script>
```

---

## 3. Fetch Data Composable

```javascript
// composables/useFetch.js
import { ref, watchEffect, toValue } from 'vue'

export function useFetch(url) {
  const data = ref(null)
  const error = ref(null)
  const loading = ref(false)
  
  const fetchData = async () => {
    loading.value = true
    error.value = null
    data.value = null
    
    try {
      const response = await fetch(toValue(url))
      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`)
      }
      data.value = await response.json()
    } catch (e) {
      error.value = e.message
    } finally {
      loading.value = false
    }
  }
  
  // Re-fetch when URL changes
  watchEffect(() => {
    fetchData()
  })
  
  return { data, error, loading, refetch: fetchData }
}
```

**Usage:**
```vue
<template>
  <div>
    <div v-if="loading">Loading...</div>
    <div v-else-if="error">Error: {{ error }}</div>
    <div v-else-if="data">
      <h2>{{ data.title }}</h2>
      <p>{{ data.body }}</p>
    </div>
    <button @click="refetch">Refetch</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useFetch } from './composables/useFetch'

const postId = ref(1)
const url = computed(() => `https://jsonplaceholder.typicode.com/posts/${postId.value}`)

const { data, error, loading, refetch } = useFetch(url)
</script>
```

---

## 4. Local Storage Composable

```javascript
// composables/useLocalStorage.js
import { ref, watch } from 'vue'

export function useLocalStorage(key, defaultValue) {
  // Initialize from localStorage or use default
  const storedValue = localStorage.getItem(key)
  const data = ref(storedValue ? JSON.parse(storedValue) : defaultValue)
  
  // Watch for changes and update localStorage
  watch(data, (newValue) => {
    localStorage.setItem(key, JSON.stringify(newValue))
  }, { deep: true })
  
  // Remove from localStorage
  const remove = () => {
    localStorage.removeItem(key)
    data.value = defaultValue
  }
  
  return { data, remove }
}
```

**Usage:**
```vue
<template>
  <div>
    <input v-model="username.data" placeholder="Username" />
    <input v-model="email.data" placeholder="Email" />
    <button @click="username.remove">Clear Username</button>
    
    <p>Stored username: {{ username.data }}</p>
    <p>Stored email: {{ email.data }}</p>
  </div>
</template>

<script setup>
import { useLocalStorage } from './composables/useLocalStorage'

const username = useLocalStorage('username', '')
const email = useLocalStorage('email', '')
</script>
```

---

## 5. Debounced Input Composable

```javascript
// composables/useDebounce.js
import { ref, watch } from 'vue'

export function useDebounce(value, delay = 500) {
  const debouncedValue = ref(value.value)
  let timeout
  
  watch(value, (newValue) => {
    clearTimeout(timeout)
    timeout = setTimeout(() => {
      debouncedValue.value = newValue
    }, delay)
  })
  
  return debouncedValue
}
```

**Usage:**
```vue
<template>
  <div>
    <input v-model="searchQuery" placeholder="Search..." />
    <p>Searching for: {{ debouncedQuery }}</p>
    <p>API calls saved: {{ searchQuery.length - debouncedQuery.length }}</p>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
import { useDebounce } from './composables/useDebounce'

const searchQuery = ref('')
const debouncedQuery = useDebounce(searchQuery, 500)

// Only make API call when debounced value changes
watch(debouncedQuery, (newQuery) => {
  if (newQuery) {
    console.log('Making API call for:', newQuery)
    // fetch(`/api/search?q=${newQuery}`)
  }
})
</script>
```

---

## 6. Dark Mode Composable

```javascript
// composables/useDarkMode.js
import { ref, watch, onMounted } from 'vue'

export function useDarkMode() {
  const isDark = ref(false)
  
  onMounted(() => {
    // Check localStorage or system preference
    const stored = localStorage.getItem('darkMode')
    if (stored !== null) {
      isDark.value = stored === 'true'
    } else {
      isDark.value = window.matchMedia('(prefers-color-scheme: dark)').matches
    }
    
    // Apply initial theme
    updateTheme()
  })
  
  const updateTheme = () => {
    if (isDark.value) {
      document.documentElement.classList.add('dark')
    } else {
      document.documentElement.classList.remove('dark')
    }
  }
  
  watch(isDark, (newValue) => {
    localStorage.setItem('darkMode', newValue.toString())
    updateTheme()
  })
  
  const toggle = () => {
    isDark.value = !isDark.value
  }
  
  return { isDark, toggle }
}
```

**Usage:**
```vue
<template>
  <div>
    <button @click="toggle">
      {{ isDark ? '☀️ Light Mode' : '🌙 Dark Mode' }}
    </button>
  </div>
</template>

<script setup>
import { useDarkMode } from './composables/useDarkMode'

const { isDark, toggle } = useDarkMode()
</script>

<style>
:root {
  --bg-color: white;
  --text-color: black;
}

.dark {
  --bg-color: #1a1a1a;
  --text-color: white;
}

body {
  background-color: var(--bg-color);
  color: var(--text-color);
}
</style>
```

---

## 7. Intersection Observer Composable

```javascript
// composables/useIntersectionObserver.js
import { ref, onMounted, onUnmounted } from 'vue'

export function useIntersectionObserver(options = {}) {
  const isVisible = ref(false)
  const targetRef = ref(null)
  let observer = null
  
  onMounted(() => {
    observer = new IntersectionObserver(([entry]) => {
      isVisible.value = entry.isIntersecting
    }, options)
    
    if (targetRef.value) {
      observer.observe(targetRef.value)
    }
  })
  
  onUnmounted(() => {
    if (observer && targetRef.value) {
      observer.unobserve(targetRef.value)
    }
  })
  
  return { isVisible, targetRef }
}
```

**Usage:**
```vue
<template>
  <div>
    <div style="height: 100vh">Scroll down...</div>
    
    <div ref="targetRef" class="box">
      <p v-if="isVisible">✅ I'm visible!</p>
      <p v-else>❌ I'm not visible</p>
    </div>
  </div>
</template>

<script setup>
import { useIntersectionObserver } from './composables/useIntersectionObserver'

const { isVisible, targetRef } = useIntersectionObserver({
  threshold: 0.5
})
</script>
```

---

## Comparison: Vue 2 Mixins vs Vue 3 Composables

### Vue 2 - Mixins (Problems)
```javascript
// mixins/counterMixin.js
export default {
  data() {
    return {
      count: 0  // ⚠️ Naming conflicts possible
    }
  },
  methods: {
    increment() {  // ⚠️ Source unclear
      this.count++
    }
  }
}

// Component using mixin
export default {
  mixins: [counterMixin],
  data() {
    return {
      count: 10  // ❌ Conflict! Which count?
    }
  }
}
```

**Problems with Mixins:**
- Naming conflicts
- Unclear source of properties
- Difficult to compose multiple mixins
- No type inference

### Vue 3 - Composables (Solutions)
```javascript
// composables/useCounter.js
export function useCounter() {
  const count = ref(0)
  const increment = () => count.value++
  return { count, increment }
}

// Component using composable
const { count: count1, increment: increment1 } = useCounter()
const { count: count2, increment: increment2 } = useCounter()

// ✅ No conflicts, clear source, easy to rename
```

**Benefits of Composables:**
- No naming conflicts (explicit imports)
- Clear source of properties
- Easy to compose multiple composables
- Excellent TypeScript support
- Better code organization
