<script setup>
import Header from './components/Header.vue'
import Hero from './components/Hero.vue'
import NewsGrid from './components/NewsGrid.vue'
import Footer from './components/Footer.vue'
</script>

<template>
  <div class="app">
    <Header />
    <main>
      <Hero />
      <NewsGrid />
    </main>
    <Footer />
  </div>
</template>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
  color: #0b1120;
  background: #ffffff;
}
main {
  flex: 1;
}
</style>
