# TypeScript Support: Vue 2 vs Vue 3

## Vue 2 - TypeScript (Limited Support)

### Component with TypeScript (Vue 2)
```vue
<template>
  <div>
    <h1>{{ title }}</h1>
    <p>Count: {{ count }}</p>
    <button @click="increment">Increment</button>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

// Need to use Vue.extend for type inference
export default Vue.extend({
  name: 'Counter',
  data() {
    return {
      title: 'Counter' as string,
      count: 0 as number
    }
  },
  computed: {
    doubleCount(): number {
      return this.count * 2
    }
  },
  methods: {
    increment(): void {
      this.count++
    }
  }
})
</script>
```

### Using vue-class-component (Vue 2)
```vue
<template>
  <div>
    <h1>{{ title }}</h1>
    <p>Count: {{ count }}</p>
    <button @click="increment">Increment</button>
  </div>
</template>

<script lang="ts">
import { Component, Vue, Prop } from 'vue-property-decorator'

@Component
export default class Counter extends Vue {
  @Prop({ type: String, required: true })
  title!: string
  
  count: number = 0
  
  get doubleCount(): number {
    return this.count * 2
  }
  
  increment(): void {
    this.count++
  }
}
</script>
```

---

## Vue 3 - TypeScript (First-Class Support)

### Basic Component with TypeScript
```vue
<template>
  <div>
    <h1>{{ title }}</h1>
    <p>Count: {{ count }}</p>
    <button @click="increment">Increment</button>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

// Type inference works automatically
const title = ref('Counter')  // Inferred as Ref<string>
const count = ref(0)          // Inferred as Ref<number>

// Computed with automatic type inference
const doubleCount = computed(() => count.value * 2)  // ComputedRef<number>

// Function with type annotations
const increment = (): void => {
  count.value++
}
</script>
```

### Props with TypeScript
```vue
<template>
  <div>
    <h2>{{ user.name }}</h2>
    <p>Age: {{ user.age }}</p>
    <p>Email: {{ user.email }}</p>
  </div>
</template>

<script setup lang="ts">
// Define interface for User
interface User {
  id: number
  name: string
  age: number
  email: string
}

// Props with type inference
interface Props {
  user: User
  isActive?: boolean
  tags?: string[]
}

// Using defineProps with TypeScript
const props = withDefaults(defineProps<Props>(), {
  isActive: false,
  tags: () => []
})

// Or using runtime declaration
const props = defineProps({
  user: {
    type: Object as PropType<User>,
    required: true
  },
  isActive: {
    type: Boolean,
    default: false
  },
  tags: {
    type: Array as PropType<string[]>,
    default: () => []
  }
})
</script>
```

### Emits with TypeScript
```vue
<template>
  <div>
    <button @click="handleUpdate">Update</button>
    <button @click="handleDelete">Delete</button>
  </div>
</template>

<script setup lang="ts">
// Define emit types
interface Emits {
  (e: 'update', id: number, value: string): void
  (e: 'delete', id: number): void
  (e: 'change', payload: { id: number; data: any }): void
}

const emit = defineEmits<Emits>()

const handleUpdate = () => {
  emit('update', 1, 'new value')  // ✅ Type-safe
  // emit('update', '1', 'value')  // ❌ TypeScript error
}

const handleDelete = () => {
  emit('delete', 1)  // ✅ Type-safe
}
</script>
```

### Composable with TypeScript
```typescript
// composables/useCounter.ts
import { ref, computed, Ref, ComputedRef } from 'vue'

interface CounterReturn {
  count: Ref<number>
  doubleCount: ComputedRef<number>
  increment: () => void
  decrement: () => void
  reset: () => void
}

export function useCounter(initialValue: number = 0): CounterReturn {
  const count = ref(initialValue)
  const doubleCount = computed(() => count.value * 2)
  
  const increment = (): void => {
    count.value++
  }
  
  const decrement = (): void => {
    count.value--
  }
  
  const reset = (): void => {
    count.value = initialValue
  }
  
  return {
    count,
    doubleCount,
    increment,
    decrement,
    reset
  }
}
```

### Fetch Composable with TypeScript
```typescript
// composables/useFetch.ts
import { ref, Ref } from 'vue'

interface UseFetchReturn<T> {
  data: Ref<T | null>
  error: Ref<Error | null>
  loading: Ref<boolean>
  refetch: () => Promise<void>
}

export function useFetch<T>(url: string): UseFetchReturn<T> {
  const data = ref<T | null>(null)
  const error = ref<Error | null>(null)
  const loading = ref<boolean>(false)
  
  const fetchData = async (): Promise<void> => {
    loading.value = true
    error.value = null
    
    try {
      const response = await fetch(url)
      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`)
      }
      data.value = await response.json()
    } catch (e) {
      error.value = e as Error
    } finally {
      loading.value = false
    }
  }
  
  fetchData()
  
  return {
    data,
    error,
    loading,
    refetch: fetchData
  }
}
```

**Usage:**
```vue
<script setup lang="ts">
import { useFetch } from './composables/useFetch'

interface Post {
  id: number
  title: string
  body: string
  userId: number
}

// Type parameter ensures data is typed as Post
const { data, error, loading } = useFetch<Post>(
  'https://jsonplaceholder.typicode.com/posts/1'
)

// data.value is typed as Post | null
// TypeScript knows about title, body, etc.
</script>

<template>
  <div v-if="data">
    <h2>{{ data.title }}</h2>
    <p>{{ data.body }}</p>
  </div>
</template>
```

### Reactive with TypeScript
```vue
<script setup lang="ts">
import { reactive } from 'vue'

// Define interface
interface User {
  id: number
  name: string
  email: string
  address: {
    street: string
    city: string
  }
}

// Type annotation for reactive
const user = reactive<User>({
  id: 1,
  name: 'John Doe',
  email: 'john@example.com',
  address: {
    street: '123 Main St',
    city: 'New York'
  }
})

// TypeScript knows all properties
user.name = 'Jane Doe'  // ✅
// user.age = 25  // ❌ TypeScript error
</script>
```

### Component Ref with TypeScript
```vue
<!-- ChildComponent.vue -->
<script setup lang="ts">
import { ref } from 'vue'

const count = ref(0)

const increment = (): void => {
  count.value++
}

// Expose with types
defineExpose({
  count,
  increment
})
</script>
```

```vue
<!-- Parent.vue -->
<template>
  <ChildComponent ref="childRef" />
  <button @click="handleClick">Increment Child</button>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import ChildComponent from './ChildComponent.vue'

// Type the ref
const childRef = ref<InstanceType<typeof ChildComponent> | null>(null)

const handleClick = () => {
  if (childRef.value) {
    childRef.value.increment()  // ✅ Type-safe
    console.log(childRef.value.count)  // ✅ Type-safe
  }
}
</script>
```

### Generic Components
```vue
<!-- GenericList.vue -->
<template>
  <ul>
    <li v-for="item in items" :key="getId(item)">
      <slot :item="item" />
    </li>
  </ul>
</template>

<script setup lang="ts" generic="T extends { id: number }">
interface Props {
  items: T[]
  getId?: (item: T) => number
}

const props = withDefaults(defineProps<Props>(), {
  getId: (item: T) => item.id
})
</script>
```

**Usage:**
```vue
<script setup lang="ts">
interface User {
  id: number
  name: string
  email: string
}

const users: User[] = [
  { id: 1, name: 'John', email: 'john@example.com' },
  { id: 2, name: 'Jane', email: 'jane@example.com' }
]
</script>

<template>
  <GenericList :items="users">
    <template #default="{ item }">
      <!-- item is typed as User -->
      <div>{{ item.name }} - {{ item.email }}</div>
    </template>
  </GenericList>
</template>
```

---

## Summary

| Feature | Vue 2 | Vue 3 |
|---------|-------|-------|
| TypeScript Support | Added later, limited | Built-in, first-class |
| Type Inference | Requires `Vue.extend()` | Automatic with `<script setup>` |
| Props Typing | Complex, verbose | Simple with generics |
| Emits Typing | Not supported | Full support |
| Composables | N/A | Excellent TS support |
| Generic Components | Not supported | Supported |
| IDE Support | Limited | Excellent (Volar) |
| Learning Curve | Steeper | Easier |
