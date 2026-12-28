<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-brand">
        <a href="#topo" class="logo" aria-label="O Fino Mercado">O Fino <span class="logo-accent">Mercado</span></a>
        <p class="footer-tagline">Notícias, cotações e análises do mercado financeiro em tempo real.</p>
      </div>
      <div class="footer-copy">
        &copy; 2026 O Fino Mercado. Todos os direitos reservados.
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  border-top: 1px solid #e2e8f0;
  background: #0b1120;
  color: #ffffff;
  padding: 36px 0;
}
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  text-align: center;
}
.footer-brand {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}
.logo {
  font-size: 1.5rem;
  font-weight: 800;
  color: #ffffff;
  text-decoration: none;
  display: flex;
  align-items: center;
  gap: 6px;
}
.logo-accent {
  color: #15803d;
}
.footer-tagline {
  margin: 0;
  font-size: 0.9rem;
  color: #94a3b8;
  max-width: 400px;
}
.footer-copy {
  margin: 12px 0 0;
  font-size: 0.85rem;
  color: #64748b;
}
</style>
