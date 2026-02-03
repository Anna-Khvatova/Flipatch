<script setup lang="ts">
  import GameField from './components/GameField.vue';


</script>

<template>
 <div class="app">
  <div class="app__logo"><img src="./logo.png" alt="Flipatch" width="30" height="30"></div>
   <GameField/>
</div>
</template>

<style scoped>
.app {
  height: 100vh;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
}

.app__logo {
  position: fixed;
  top: 20px;
  left: 20px;
  overflow: hidden;
}

.app__logo img {
  display: block;
}
</style>
