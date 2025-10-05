# New Features in Vue 3

## 1. Teleport (Portal)

Teleport allows you to render content in a different part of the DOM tree, outside your component's hierarchy.

```vue
<!-- MyModal.vue -->
<template>
  <button @click="showModal = true">Open Modal</button>
  
  <!-- Teleport to body element -->
  <Teleport to="body">
    <div v-if="showModal" class="modal-overlay">
      <div class="modal">
        <h2>Modal Title</h2>
        <p>This is rendered at the end of body, not in component hierarchy!</p>
        <button @click="showModal = false">Close</button>
      </div>
    </div>
  </Teleport>
</template>

<script setup>
import { ref } from 'vue'

const showModal = ref(false)
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal {
  background: white;
  padding: 2rem;
  border-radius: 8px;
}
</style>
```

**Use Cases:**
- Modals
- Tooltips
- Notifications
- Dropdowns

---

## 2. Suspense

Suspense handles async dependencies in your component tree with loading states.

```vue
<!-- App.vue -->
<template>
  <Suspense>
    <!-- Component with async setup -->
    <template #default>
      <AsyncUserProfile :user-id="userId" />
    </template>
    
    <!-- Loading state -->
    <template #fallback>
      <div>Loading user profile...</div>
    </template>
  </Suspense>
</template>

<script setup>
import { ref } from 'vue'
import AsyncUserProfile from './AsyncUserProfile.vue'

const userId = ref(123)
</script>
```

```vue
<!-- AsyncUserProfile.vue -->
<template>
  <div>
    <h2>{{ user.name }}</h2>
    <p>Email: {{ user.email }}</p>
    <p>Posts: {{ posts.length }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps(['userId'])

// Async setup - Suspense will wait for these
const user = ref(await fetchUser(props.userId))
const posts = ref(await fetchUserPosts(props.userId))

async function fetchUser(id) {
  const response = await fetch(`/api/users/${id}`)
  return response.json()
}

async function fetchUserPosts(id) {
  const response = await fetch(`/api/users/${id}/posts`)
  return response.json()
}
</script>
```

**Nested Suspense:**
```vue
<template>
  <Suspense>
    <template #default>
      <UserDashboard>
        <!-- Nested Suspense for independent loading -->
        <Suspense>
          <template #default>
            <UserPosts />
          </template>
          <template #fallback>
            <div>Loading posts...</div>
          </template>
        </Suspense>
      </UserDashboard>
    </template>
    <template #fallback>
      <div>Loading dashboard...</div>
    </template>
  </Suspense>
</template>
```

---

## 3. Emits Option (Explicit Event Declaration)

Vue 3 allows (and recommends) explicitly declaring component events.

```vue
<!-- ChildComponent.vue -->
<template>
  <div>
    <button @click="handleClick">Click Me</button>
    <input @input="handleInput" />
  </div>
</template>

<script setup>
// Explicitly declare emitted events
const emit = defineEmits(['click', 'update', 'delete'])

// Or with validation
const emit = defineEmits({
  click: null, // No validation
  update: (payload) => {
    // Validate payload
    if (payload && typeof payload.id === 'number') {
      return true
    }
    console.warn('Invalid update payload')
    return false
  },
  delete: (id) => {
    return typeof id === 'number'
  }
})

const handleClick = () => {
  emit('click')
}

const handleInput = (event) => {
  emit('update', { id: 1, value: event.target.value })
}
</script>
```

**Options API:**
```vue
<script>
export default {
  emits: {
    // Validation
    submit: (payload) => {
      if (payload.email && payload.password) {
        return true
      }
      return false
    }
  },
  methods: {
    handleSubmit() {
      this.$emit('submit', {
        email: 'user@example.com',
        password: 'secret'
      })
    }
  }
}
</script>
```

---

## 4. Multiple v-models

```vue
<!-- Parent.vue -->
<template>
  <UserForm
    v-model:first-name="firstName"
    v-model:last-name="lastName"
    v-model:age="age"
  />
  
  <div>
    <p>First: {{ firstName }}</p>
    <p>Last: {{ lastName }}</p>
    <p>Age: {{ age }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import UserForm from './UserForm.vue'

const firstName = ref('')
const lastName = ref('')
const age = ref(0)
</script>
```

```vue
<!-- UserForm.vue -->
<template>
  <form>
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
      type="number"
      :value="age"
      @input="$emit('update:age', parseInt($event.target.value))"
      placeholder="Age"
    />
  </form>
</template>

<script setup>
defineProps({
  firstName: String,
  lastName: String,
  age: Number
})

defineEmits([
  'update:firstName',
  'update:lastName',
  'update:age'
])
</script>
```

---

## 5. Script Setup Syntax

The `<script setup>` syntax is a compile-time syntactic sugar for Composition API.

**Before (Composition API without setup):**
```vue
<script>
import { ref, computed } from 'vue'
import MyComponent from './MyComponent.vue'

export default {
  components: {
    MyComponent
  },
  props: {
    title: String
  },
  emits: ['update'],
  setup(props, { emit }) {
    const count = ref(0)
    const double = computed(() => count.value * 2)
    
    const increment = () => {
      count.value++
      emit('update', count.value)
    }
    
    return {
      count,
      double,
      increment
    }
  }
}
</script>
```

**After (with `<script setup>`):**
```vue
<script setup>
import { ref, computed } from 'vue'
import MyComponent from './MyComponent.vue'

// Props
const props = defineProps({
  title: String
})

// Emits
const emit = defineEmits(['update'])

// State
const count = ref(0)
const double = computed(() => count.value * 2)

// Methods
const increment = () => {
  count.value++
  emit('update', count.value)
}

// Everything is automatically exposed to template
// Components are automatically registered
</script>
```

**Benefits:**
- Less boilerplate
- Better runtime performance
- Better TypeScript inference
- Automatic component registration
- No need to return values

---

## 6. CSS v-bind

Bind JavaScript state to CSS variables.

```vue
<template>
  <div class="box">
    <p>This box changes color!</p>
    <button @click="changeColor">Change Color</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const color = ref('#3498db')
const size = ref(200)

const changeColor = () => {
  const colors = ['#3498db', '#e74c3c', '#2ecc71', '#f39c12']
  color.value = colors[Math.floor(Math.random() * colors.length)]
}
</script>

<style scoped>
.box {
  /* Bind JavaScript variables to CSS */
  background-color: v-bind(color);
  width: v-bind(size + 'px');
  height: v-bind(size + 'px');
  padding: 20px;
  border-radius: 8px;
  transition: background-color 0.3s;
}
</style>
```

---

## 7. defineExpose (Script Setup)

By default, components using `<script setup>` don't expose anything to parent refs. Use `defineExpose` to explicitly expose properties/methods.

```vue
<!-- ChildComponent.vue -->
<template>
  <div>
    <p>Count: {{ count }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const count = ref(0)
const internalValue = ref('secret')

const increment = () => {
  count.value++
}

const reset = () => {
  count.value = 0
}

// Explicitly expose only what parent should access
defineExpose({
  count,
  increment,
  reset
  // internalValue is NOT exposed
})
</script>
```

```vue
<!-- Parent.vue -->
<template>
  <div>
    <ChildComponent ref="childRef" />
    <button @click="incrementChild">Increment Child</button>
    <button @click="resetChild">Reset Child</button>
    <button @click="logCount">Log Count</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import ChildComponent from './ChildComponent.vue'

const childRef = ref(null)

const incrementChild = () => {
  childRef.value.increment()
}

const resetChild = () => {
  childRef.value.reset()
}

const logCount = () => {
  console.log(childRef.value.count)
  // console.log(childRef.value.internalValue) // ❌ Not accessible
}
</script>
```
