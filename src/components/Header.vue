<script setup>
const links = [
  { to: '#topo', label: 'Início' },
  { to: '#mercado', label: 'Mercado' },
  { to: '#acoes', label: 'Ações' },
  { to: '#cripto', label: 'Criptomoedas' },
  { to: '#economia', label: 'Economia' },
  { to: '#opiniao', label: 'Opinião' },
]
</script>

<template>
  <header class="header">
    <div class="container">
      <a href="#topo" class="logo" aria-label="O Fino Mercado">O Fino <span class="logo-accent">Mercado</span></a>
      <nav class="nav">
        <ul class="nav-list">
          <li v-for="link in links" :key="link.to" class="nav-item">
            <a :href="link.to" class="nav-link">{{ link.label }}</a>
          </li>
        </ul>
      </nav>
      <button class="nav-toggle" aria-label="Abrir menu">
        <span></span><span></span><span></span>
      </button>
    </div>
  </header>
</template>

<style scoped>
.header {
  position: sticky;
  top: 0;
  z-index: 50;
  background: rgba(255, 255, 255, 0.92);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid #e2e8f0;
}
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
  height: 64px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
}
.logo {
  font-size: 1.5rem;
  font-weight: 800;
  color: #0b1120;
  text-decoration: none;
  display: flex;
  align-items: center;
  gap: 6px;
}
.logo-accent {
  color: #15803d;
}
.nav-list {
  display: flex;
  gap: 26px;
  list-style: none;
  margin: 0;
  padding: 0;
  align-items: center;
}
.nav-link {
  color: #334155;
  text-decoration: none;
  font-weight: 600;
  font-size: 0.95rem;
}
.nav-link:hover {
  color: #15803d;
}
.nav-toggle {
  display: none;
  background: none;
  border: none;
  cursor: pointer;
  padding: 6px;
}
.nav-toggle span {
  display: block;
  width: 22px;
  height: 2px;
  background: #0b1120;
  margin: 4px 0;
  border-radius: 2px;
}
@media (max-width: 768px) {
  .nav {
    position: fixed;
    inset: 64px 0 0 0;
    background: #ffffff;
    border-bottom: 1px solid #e2e8f0;
    transform: translateX(-100%);
    transition: transform 0.25s ease;
    flex-direction: column;
    align-items: stretch;
    width: 100%;
    padding: 24px 0;
  }
  .nav-list {
    flex-direction: column;
    gap: 0;
    align-items: center;
    padding: 0 20px;
  }
  .nav-item {
    width: 100%;
    text-align: center;
  }
  .nav-link {
    display: block;
    padding: 16px 0;
    font-size: 1.1rem;
    border-bottom: 1px solid #f1f5f9;
  }
  .nav-toggle {
    display: block;
  }
}
</style>
