# Reactivity System: Vue 2 vs Vue 3

## 1. Adding New Properties

### Vue 2 - Requires Vue.set()
```vue
<template>
  <div>
    <p>Name: {{ user.name }}</p>
    <p>Age: {{ user.age }}</p>
    <button @click="addAge">Add Age</button>
  </div>
</template>

<script>
import Vue from 'vue'

export default {
  data() {
    return {
      user: {
        name: 'John'
        // age property doesn't exist yet
      }
    }
  },
  methods: {
    addAge() {
      // ❌ This won't be reactive in Vue 2
      // this.user.age = 25
      
      // ✅ Must use Vue.set() for reactivity
      Vue.set(this.user, 'age', 25)
      
      // Or use this.$set()
      // this.$set(this.user, 'age', 25)
    }
  }
}
</script>
```

### Vue 3 - Automatic Detection
```vue
<template>
  <div>
    <p>Name: {{ user.name }}</p>
    <p>Age: {{ user.age }}</p>
    <button @click="addAge">Add Age</button>
  </div>
</template>

<script setup>
import { reactive } from 'vue'

const user = reactive({
  name: 'John'
  // age property doesn't exist yet
})

const addAge = () => {
  // ✅ This works perfectly in Vue 3 - automatically reactive!
  user.age = 25
}
</script>
```

---

## 2. Array Manipulation

### Vue 2 - Limited Array Reactivity
```vue
<script>
export default {
  data() {
    return {
      items: ['a', 'b', 'c']
    }
  },
  methods: {
    updateItem() {
      // ❌ This won't trigger reactivity in Vue 2
      // this.items[1] = 'x'
      
      // ✅ Must use Vue.set() or array methods
      this.$set(this.items, 1, 'x')
      
      // Or use array methods that Vue 2 patches:
      // this.items.splice(1, 1, 'x')
    },
    changeLength() {
      // ❌ This won't trigger reactivity in Vue 2
      // this.items.length = 0
      
      // ✅ Must use array methods
      this.items.splice(0)
    }
  }
}
</script>
```

### Vue 3 - Full Array Reactivity
```vue
<script setup>
import { reactive } from 'vue'

const items = reactive(['a', 'b', 'c'])

const updateItem = () => {
  // ✅ Direct index assignment works in Vue 3
  items[1] = 'x'
}

const changeLength = () => {
  // ✅ Length modification works in Vue 3
  items.length = 0
}
</script>
```

---

## 3. ref() vs reactive()

### Vue 3 - ref() for Primitives
```vue
<script setup>
import { ref } from 'vue'

// ref() is used for primitive values
const count = ref(0)
const name = ref('John')
const isActive = ref(true)

// Access/modify using .value
console.log(count.value) // 0
count.value++
name.value = 'Jane'

// In template, .value is automatically unwrapped
</script>

<template>
  <div>
    <!-- No need for .value in template -->
    <p>Count: {{ count }}</p>
    <p>Name: {{ name }}</p>
  </div>
</template>
```

### Vue 3 - reactive() for Objects
```vue
<script setup>
import { reactive } from 'vue'

// reactive() is used for objects/arrays
const user = reactive({
  name: 'John',
  age: 25,
  address: {
    city: 'New York'
  }
})

// No .value needed - direct property access
console.log(user.name) // 'John'
user.age = 26
user.address.city = 'Boston'

// Deep reactivity by default
</script>

<template>
  <div>
    <p>Name: {{ user.name }}</p>
    <p>Age: {{ user.age }}</p>
    <p>City: {{ user.address.city }}</p>
  </div>
</template>
```

---

## 4. Deleting Properties

### Vue 2 - Requires Vue.delete()
```javascript
export default {
  data() {
    return {
      user: {
        name: 'John',
        age: 25
      }
    }
  },
  methods: {
    removeAge() {
      // ❌ This won't trigger reactivity in Vue 2
      // delete this.user.age
      
      // ✅ Must use Vue.delete()
      this.$delete(this.user, 'age')
    }
  }
}
```

### Vue 3 - Direct Delete Works
```javascript
import { reactive } from 'vue'

const user = reactive({
  name: 'John',
  age: 25
})

const removeAge = () => {
  // ✅ Direct delete works in Vue 3
  delete user.age
}
```

---

## Summary

| Feature | Vue 2 | Vue 3 |
|---------|-------|-------|
| Add new property | `Vue.set()` required | Direct assignment works |
| Delete property | `Vue.delete()` required | Direct delete works |
| Array index assignment | `Vue.set()` required | Direct assignment works |
| Array length modification | Array methods required | Direct modification works |
| Implementation | Object.defineProperty | ES6 Proxy |
| Deep reactivity | Yes | Yes |
| Performance | Good | Better |
