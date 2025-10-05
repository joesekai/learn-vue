# Vue 2 vs Vue 3 - Comparison Examples

> **Note:** This is the `v3-vs-v2` branch containing comprehensive examples comparing Vue 2 and Vue 3. This branch is for learning and reference purposes.

## 📚 What's in This Branch

This branch contains detailed code examples demonstrating the differences between Vue 2 and Vue 3:
- **Side-by-side comparisons** of Vue 2 and Vue 3 syntax
- **Working examples** of new Vue 3 features
- **Migration patterns** and best practices
- **TypeScript integration** examples

## 🎯 Vue 2 vs Vue 3 Examples

Check out the [`/examples`](./examples) directory for detailed code examples covering:

1. **Component Basics** - Options API, Composition API, lifecycle hooks
2. **Reactivity System** - ref(), reactive(), and how reactivity changed
3. **Template Features** - Fragments, v-model, filters, and more
4. **New Vue 3 Features** - Teleport, Suspense, multiple v-models, `<script setup>`
5. **Composables** - Reusable logic patterns (replacing mixins)
6. **TypeScript Support** - First-class TypeScript integration in Vue 3

[→ Browse all examples](./examples/README.md)

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd)
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Type Support for `.vue` Imports in TS

TypeScript cannot handle type information for `.vue` imports by default, so we replace the `tsc` CLI with `vue-tsc` for type checking. In editors, we need [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) to make the TypeScript language service aware of `.vue` types.

## 🚀 Exploring the Examples

### 1. Browse the Examples Directory

All comparison examples are in the [`/examples`](./examples) directory. Each file contains:
- Vue 2 code examples
- Vue 3 equivalent code
- Explanations of what changed and why

### 2. Run the Project (Optional)

If you want to experiment with the code:

```sh
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Lint code
npm run lint
```

## 📖 Learning Resources

### Official Documentation
- [Vue 3 Documentation](https://vuejs.org/)
- [Vue 3 Migration Guide](https://v3-migration.vuejs.org/)
- [Composition API Guide](https://vuejs.org/guide/extras/composition-api-faq.html)
- [TypeScript with Vue](https://vuejs.org/guide/typescript/overview.html)

### Key Differences: Vue 2 vs Vue 3

#### **Performance**
- ⚡ **41% smaller bundle size** (13.5kb vs 23kb gzipped)
- 🚀 **Faster rendering** with rewritten virtual DOM
- 💾 **Better memory usage** with improved reactivity system

#### **Developer Experience**
- 🎨 **Composition API** - Better code organization and reusability
- 📘 **First-class TypeScript support** - Built with TypeScript from the ground up
- ✨ **`<script setup>`** - Less boilerplate, cleaner code
- 🔧 **Better IDE support** with Volar

#### **New Features**
- 🎯 **Teleport** - Render content anywhere in the DOM
- ⏳ **Suspense** - Handle async components elegantly
- 🔀 **Multiple v-models** - Bind multiple values on custom components
- 📦 **Fragments** - Multiple root elements in templates

#### **Breaking Changes**
- ❌ **Filters removed** - Use methods or computed properties instead
- 🔄 **Global API changes** - `createApp()` instead of `new Vue()`
- 🔁 **Lifecycle hooks renamed** - `beforeDestroy` → `beforeUnmount`, `destroyed` → `unmounted`
- 🎯 **v-model changes** - Different syntax for custom components

## 🛠️ Tech Stack

- **Vue 3** - Progressive JavaScript framework
- **TypeScript** - Type-safe JavaScript
- **Vite** - Next-generation frontend tooling
- **ESLint** - Code linting and formatting
- **Prettier** - Code formatting

## 📝 Additional Configuration

See [Vite Configuration Reference](https://vite.dev/config/) for customization options.

## 💡 How to Use This Branch

1. **Read the examples** - Start with [`/examples/README.md`](./examples/README.md) for an overview
2. **Compare syntax** - See how the same functionality is implemented in Vue 2 vs Vue 3
3. **Try the code** - Copy examples into your own projects to experiment
4. **Learn patterns** - Understand why Vue 3 made certain design decisions

## 🎓 Learning Path

**Recommended order for beginners:**
1. Start with [Component Basics](./examples/1-component-basics.md)
2. Understand [Reactivity System](./examples/2-reactivity-system.md)
3. Explore [Template Features](./examples/3-template-features.md)
4. Learn [New Vue 3 Features](./examples/4-new-vue3-features.md)
5. Master [Composables](./examples/5-composables-reusability.md)
6. Dive into [TypeScript Support](./examples/6-typescript-support.md)

## 📄 About This Branch

This branch is maintained separately for educational purposes and contains examples that may not be part of the main application. It serves as a reference guide for developers learning Vue 3 or migrating from Vue 2.
