<script setup>
import NavBar from "./components/NavBar.vue";
</script>

<template>
  <NavBar />
  <router-view />
</template>

<style scoped>
.navbar {
  background-color: rgb(217, 223, 250) !important;
}
.nav-link {
  color: rgb(255, 255, 255) !important;
  font-weight: 500;
}
.nav-link:hover {
  text-decoration: underline;
}
</style>
