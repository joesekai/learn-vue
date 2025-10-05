# Template Features: Vue 2 vs Vue 3

## 1. Multiple Root Elements (Fragments)

### Vue 2 - Single Root Required
```vue
<template>
  <!-- ❌ This will cause an error in Vue 2 -->
  <!-- <h1>Title</h1>
  <p>Content</p>
  <button>Click</button> -->
  
  <!-- ✅ Must wrap in a single root element -->
  <div>
    <h1>Title</h1>
    <p>Content</p>
    <button>Click</button>
  </div>
</template>
```

### Vue 3 - Multiple Roots Allowed (Fragments)
```vue
<template>
  <!-- ✅ Multiple root elements work in Vue 3 -->
  <h1>Title</h1>
  <p>Content</p>
  <button>Click</button>
</template>

<script setup>
// No wrapper div needed!
</script>
```

---

## 2. v-model on Custom Components

### Vue 2 - Single v-model
```vue
<!-- Parent Component - Vue 2 -->
<template>
  <CustomInput v-model="searchText" />
  <!-- Equivalent to: -->
  <!-- <CustomInput 
    :value="searchText" 
    @input="searchText = $event" 
  /> -->
</template>

<!-- CustomInput.vue - Vue 2 -->
<template>
  <input 
    :value="value"
    @input="$emit('input', $event.target.value)"
  />
</template>

<script>
export default {
  props: ['value']
}
</script>
```

### Vue 3 - Multiple v-models
```vue
<!-- Parent Component - Vue 3 -->
<template>
  <UserForm 
    v-model:firstName="first"
    v-model:lastName="last"
    v-model:email="email"
  />
</template>

<script setup>
import { ref } from 'vue'

const first = ref('')
const last = ref('')
const email = ref('')
</script>

<!-- UserForm.vue - Vue 3 -->
<template>
  <div>
    <input 
      :value="firstName"
      @input="$emit('update:firstName', $event.target.value)"
      placeholder="First Name"
    />
    <input 
      :value="lastName"
      @input="$emit('update:lastName', $event.target.value)"
      placeholder="Last Name"
    />
    <input 
      :value="email"
      @input="$emit('update:email', $event.target.value)"
      placeholder="Email"
    />
  </div>
</template>

<script setup>
defineProps(['firstName', 'lastName', 'email'])
defineEmits(['update:firstName', 'update:lastName', 'update:email'])
</script>
```

---

## 3. Filters (Removed in Vue 3)

### Vue 2 - Filters
```vue
<template>
  <div>
    <!-- Using filters in Vue 2 -->
    <p>{{ price | currency }}</p>
    <p>{{ date | formatDate }}</p>
    <p>{{ text | uppercase | truncate(20) }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      price: 99.99,
      date: new Date(),
      text: 'Hello World'
    }
  },
  filters: {
    currency(value) {
      return '$' + value.toFixed(2)
    },
    formatDate(value) {
      return value.toLocaleDateString()
    },
    uppercase(value) {
      return value.toUpperCase()
    },
    truncate(value, length) {
      return value.substring(0, length) + '...'
    }
  }
}
</script>
```

### Vue 3 - Use Methods or Computed Properties
```vue
<template>
  <div>
    <!-- Use methods instead of filters -->
    <p>{{ currency(price) }}</p>
    <p>{{ formatDate(date) }}</p>
    <p>{{ truncate(uppercase(text), 20) }}</p>
    
    <!-- Or computed properties -->
    <p>{{ formattedPrice }}</p>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const price = ref(99.99)
const date = ref(new Date())
const text = ref('Hello World')

// Helper functions
const currency = (value) => '$' + value.toFixed(2)
const formatDate = (value) => value.toLocaleDateString()
const uppercase = (value) => value.toUpperCase()
const truncate = (value, length) => value.substring(0, length) + '...'

// Or as computed
const formattedPrice = computed(() => currency(price.value))
</script>
```

---

## 4. v-for with v-if

### Vue 2 - v-for has higher priority
```vue
<template>
  <!-- Vue 2: v-for has higher priority than v-if -->
  <!-- This works but is inefficient -->
  <li v-for="user in users" v-if="user.isActive" :key="user.id">
    {{ user.name }}
  </li>
  
  <!-- Better approach in Vue 2: use computed property -->
  <li v-for="user in activeUsers" :key="user.id">
    {{ user.name }}
  </li>
</template>

<script>
export default {
  data() {
    return {
      users: [
        { id: 1, name: 'John', isActive: true },
        { id: 2, name: 'Jane', isActive: false },
        { id: 3, name: 'Bob', isActive: true }
      ]
    }
  },
  computed: {
    activeUsers() {
      return this.users.filter(user => user.isActive)
    }
  }
}
</script>
```

### Vue 3 - v-if has higher priority
```vue
<template>
  <!-- Vue 3: v-if has higher priority than v-for -->
  <!-- This will cause an error if used together on same element -->
  
  <!-- ✅ Use template wrapper -->
  <template v-if="showUsers">
    <li v-for="user in users" :key="user.id">
      {{ user.name }}
    </li>
  </template>
  
  <!-- ✅ Or use computed property (recommended) -->
  <li v-for="user in activeUsers" :key="user.id">
    {{ user.name }}
  </li>
</template>

<script setup>
import { ref, computed } from 'vue'

const showUsers = ref(true)
const users = ref([
  { id: 1, name: 'John', isActive: true },
  { id: 2, name: 'Jane', isActive: false },
  { id: 3, name: 'Bob', isActive: true }
])

const activeUsers = computed(() => 
  users.value.filter(user => user.isActive)
)
</script>
```

---

## 5. Async Components

### Vue 2
```javascript
// Vue 2 - Simple async component
const AsyncComponent = () => import('./MyComponent.vue')

// Vue 2 - Advanced async component
const AsyncComponent = () => ({
  component: import('./MyComponent.vue'),
  loading: LoadingComponent,
  error: ErrorComponent,
  delay: 200,
  timeout: 3000
})

export default {
  components: {
    AsyncComponent
  }
}
```

### Vue 3 - defineAsyncComponent
```javascript
import { defineAsyncComponent } from 'vue'

// Vue 3 - Simple async component
const AsyncComponent = defineAsyncComponent(() =>
  import('./MyComponent.vue')
)

// Vue 3 - Advanced async component with options
const AsyncComponent = defineAsyncComponent({
  loader: () => import('./MyComponent.vue'),
  loadingComponent: LoadingComponent,
  errorComponent: ErrorComponent,
  delay: 200,
  timeout: 3000,
  suspensible: true, // New in Vue 3
  onError(error, retry, fail, attempts) {
    if (attempts <= 3) {
      retry()
    } else {
      fail()
    }
  }
})
```
