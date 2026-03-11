<template>
  <Buttoncounter></Buttoncounter>
  <ButtonCounter></ButtonCounter>

  <button-counter></button-counter> 

  <hr /> 

  <div style="background-color: orange; padding: 5px;"> This is the root component
  <ComponentA></ComponentA>
  <ComponentA></ComponentA>
  </div>
</template>

<script setup>
import Buttoncounter from './buttoncounter.vue';
import ComponentA from '@/ComponentA.vue';

</script>

<style scoped>

</style>