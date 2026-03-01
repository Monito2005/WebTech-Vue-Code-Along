<template>
  <h1>{{ message }}</h1>
  <img v-bind:src="imageurl" alt="" />
  <br />
   <img :src="imageurl" alt="" />

  <button @click="changeImg">Change Image</button>
  <hr />
  <input type="text" :value="defaultinputText" />
  <hr />
  <p :class="className">Harry Potter</p>

  <p :class="{inactive: isInactive, center: isCenter}">Harry Potter</p>
  <p :class="['active', 'center']">Harry Potter</p>

  </template>

  <script setup>
import { ref } from 'vue';

    let message = "Hello V-Bind";

    let imageurl = ref('/public/img/banner_1.jpg');

    function changeImg() {
      imageurl.value = "/public/img/banner_2.jpg";
    }

    let defaultinputText = "write something here...";

    let className = "active";

    let isInactive = ref(false);
    let isCenter = ref(false);

  </script>

  <style scoped>
  img{
    max-width: 300px;
  }

  .active{
    color: green;
  }

  .inactive{
    color: red;
    text-decoration: line-through;
  }

  .center{
    text-align: center;
  }
</style>