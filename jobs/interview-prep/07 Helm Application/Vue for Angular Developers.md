---
title: Vue for Angular Developers
tags: [helm, vue, angular, cheatsheet]
aliases: [Vue 3 cheat sheet, Vue vs Angular, Vue 2 vs Vue 3]
---
# Vue for Angular Developers

> [!abstract] Definition (brief)
> **Vue** is a progressive JavaScript framework for building UIs from **single-file components** (`.vue`: template + script + style) with a fine-grained **reactivity system**. Vue 3 (Composition API, `<script setup>`, Proxy-based reactivity) is current; the Helm job accepts **Vue 2 or 3**, so know the Options API too.

## Concept map

| Angular | Vue 3 |
|---|---|
| Component class + template | Single-file component (`<template>`, `<script setup>`, `<style>`) |
| `{{ value }}` | `{{ value }}` |
| `[prop]="x"` | `:prop="x"` (`v-bind`) |
| `(click)="fn()"` | `@click="fn"` (`v-on`) |
| `[(ngModel)]="x"` | `v-model="x"` |
| `@if` / `*ngIf` | `v-if` / `v-else` / `v-show` |
| `@for (x of xs; track x.id)` | `v-for="x in xs" :key="x.id"` |
| `[class.active]="on"` | `:class="{ active: on }"` |
| `input()` / `@Input()` | `defineProps<{...}>()` |
| `output()` / `@Output()` | `defineEmits<{...}>()` |
| `signal()` | `ref()` |
| `computed()` | `computed()` |
| `effect()` | `watch()` / `watchEffect()` |
| Service + DI | Composable function (`useX()`), `provide` / `inject`, Pinia store |
| NgRx / signal store | **Pinia** (Vuex in Vue 2) |
| Angular Router | **Vue Router** |
| `ngOnInit`, `ngOnDestroy` | `onMounted`, `onUnmounted` |
| `ng-content` | `<slot />` |
| Pipes | Methods, computed values, filters (Vue 2 only) |

## A component (Vue 3, `<script setup>` + TypeScript)

```vue
<script setup lang="ts">
import { ref, computed, watch, onMounted } from 'vue'

interface Vessel { id: number; name: string; status: 'active' | 'docked' }

const props = defineProps<{ vessels: Vessel[] }>()
const emit  = defineEmits<{ (e: 'select', id: number): void }>()

const query = ref('')
const filtered = computed(() =>
  props.vessels.filter(v => v.name.toLowerCase().includes(query.value.toLowerCase())))

watch(query, q => console.log('search changed', q))
onMounted(() => console.log('mounted'))
</script>

<template>
  <input v-model="query" placeholder="Search vessels" />
  <ul>
    <li v-for="v in filtered" :key="v.id" :class="{ docked: v.status === 'docked' }" @click="emit('select', v.id)">
      {{ v.name }}
    </li>
    <li v-if="!filtered.length">No vessels</li>
  </ul>
</template>

<style scoped>
.docked { opacity: .6 }
</style>
```
Remember: in `<script>` you access refs with **`.value`**; in the template Vue unwraps them for you.

## Reactivity: `ref` vs `reactive`

```ts
const count = ref(0)                 // primitive or object; use count.value
const form  = reactive({ name: '' }) // object only; no .value, but don't destructure (loses reactivity)
const { name } = toRefs(form)        // keeps reactivity when destructuring
```
Vue 3 reactivity uses **Proxies** (tracks added/removed properties). Vue 2 used `Object.defineProperty`, which couldn't detect new properties (hence `Vue.set`).

## Pinia store

```ts
// stores/vessels.ts
export const useVesselStore = defineStore('vessels', () => {
  const items = ref<Vessel[]>([])
  const loading = ref(false)
  const active = computed(() => items.value.filter(v => v.status === 'active'))

  async function load() {
    loading.value = true
    try { items.value = await (await fetch('/api/vessels')).json() }
    finally { loading.value = false }
  }
  return { items, loading, active, load }
})
```
Use it: `const store = useVesselStore(); onMounted(store.load)`.

## Vue Router

```ts
const router = createRouter({
  history: createWebHistory(),
  routes: [
    { path: '/vessels', component: () => import('./views/VesselList.vue') },     // lazy
    { path: '/vessels/:id', component: () => import('./views/VesselDetail.vue'), props: true },
  ],
})
router.beforeEach((to) => { /* guards: auth checks */ })
```

## Vue 2 / Options API (the job accepts Vue 2)

```vue
<script>
export default {
  props: { vessels: Array },
  data() { return { query: '' } },
  computed: { filtered() { return this.vessels.filter(v => v.name.includes(this.query)) } },
  watch: { query(q) { /* ... */ } },
  methods: { select(id) { this.$emit('select', id) } },
  mounted() { /* ... */ },
}
</script>
```
Differences from Vue 3: Options API by default, `this` everywhere, **Vuex** for state, `filters`, mixins, `v-model` on components uses `value`/`input` (Vue 3 uses `modelValue`/`update:modelValue`), `Vue.set` for new reactive properties.

## Interview Q&A

> [!question]- Options API vs Composition API?
> Options groups code by type (data, methods, computed). Composition groups by feature and allows reusable composables with better TypeScript support.

> [!question]- How does Vue reactivity work?
> Reading a reactive value inside an effect (template render, `computed`, `watch`) records a dependency; writing to it triggers those effects. Vue 3 does this with Proxies.

> [!question]- `computed` vs `watch`?
> `computed` derives a cached value from other state. `watch` runs side effects when something changes (API calls, logging).

> [!question]- Why `:key` in `v-for`?
> Stable identity so Vue reuses and reorders DOM nodes correctly.

> [!question]- Props down, events up?
> Same as Angular and React: parents pass props, children emit events. Don't mutate props; use `v-model` / emits.

> [!question]- How is Vue different from Angular?
> Smaller and more flexible; you pick router, state and tooling (Vue Router, Pinia, Vite) instead of getting a full framework. Angular is opinionated, with DI, RxJS and forms built in.

Related: [[Gap-Closing Plan]] · [[React Bindings]] · [[State Management]] · [[Angular 18 to 19]]
