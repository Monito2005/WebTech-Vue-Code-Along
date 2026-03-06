<template>
  <h1>{{ message }}</h1>
  <div class="card">
    <h2 ref="title">This is the App component.</h2>
    <h2>Number: {{ number }}</h2>
    <button @click="number++">Increment number by one</button>
    <button @click="isShow = !isShow">Toggle component1</button>
    <Component1 v-if="isShow"></Component1>
  </div>
</template>



<script setup>

import {

  ref,
  onBeforeMount,
  onMounted,
  onBeforeUpdate,
  onUpdated,
  onBeforeUnmount,
  onUnmounted,
  watch
} from 'vue'

import Component1 from './Component1.vue'
let message = ref('Hello, Lifecycle Hooks!')

let number = ref(1)
let title = ref(null)
let isShow = ref(true)

console.log('app component is setup.')



onBeforeMount(() => {
  console.log('app component is before mount.')
  console.log(number.value)
  console.log(title.value)
})
onBeforeUpdate(() => {
  console.log('app component is before update.')
})
onUpdated(() => {
  console.log('app component is updated.')
})
onBeforeUnmount(() => {
  console.log('app component is before unmount.')
})
onUnmounted(() => {
  console.log('app component is unmounted.')
})
watch(number, () => {
  console.log('number changes, omg')
})


</script>

<style scoped>
.card {
  background-color: purple;
  color: white;
  padding: 20px 10px;
  margin-bottom: 10px;
}
</style>