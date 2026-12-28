<script setup>
const featured = {
  title: 'Ibovespa fecha em alta com otimismo no mercado externo',
  summary:
    'O índice brasileiro avançou 1,2% nesta sessão, puxado por bancos e siderúrgicas, acompanhando o clima positivo nos mercados internacionais.',
  category: 'Mercado',
  time: '14h32',
  image:
    'https://images.unsplash.com/photo-1611974810088-9e98ca424f4a?q=80&w=1200&auto=format&fit=crop',
}
</script>

<template>
  <section class="hero" id="topo" aria-labelledby="hero-title">
    <div class="hero-content">
      <span class="badge">{{ featured.category }}</span>
      <h1 id="hero-title" class="hero-title">{{ featured.title }}</h1>
      <p class="hero-summary">{{ featured.summary }}</p>
      <div class="hero-meta">
        <time>{{ featured.time }}</time>
        <span class="divider">·</span>
        <span>Leitura de 5 min</span>
      </div>
    </div>
    <img
      class="hero-image"
      :src="featured.image"
      :alt="featured.title"
      importance="high"
      decoding="async"
      loading="eager"
    />
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  padding: 28px 20px 60px;
  background: linear-gradient(180deg, #0b1120 0%, #0b1120 45%, transparent 100%);
  color: #ffffff;
  overflow: hidden;
}
.hero-content {
  position: relative;
  z-index: 2;
  max-width: 800px;
}
.badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px 12px;
  background: #15803d;
  color: #fff;
  border-radius: 999px;
  font-size: 0.85rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  margin-bottom: 16px;
}
.hero-title {
  font-size: clamp(2rem, 5vw, 3rem);
  font-weight: 800;
  line-height: 1.15;
  margin: 0 0 16px;
  letter-spacing: -0.02em;
}
.hero-summary {
  font-size: clamp(1.1rem, 2vw, 1.4rem);
  line-height: 1.5;
  color: #e2e8f0;
  margin: 0 0 20px;
  font-weight: 400;
}
.hero-meta {
  display: flex;
  gap: 14px;
  align-items: center;
  color: #94a3b8;
  font-size: 0.9rem;
}
.divider {
  color: #334155;
}
.hero-image {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0.45;
  pointer-events: none;
}
@media (min-width: 768px) {
  .hero {
    padding: 56px 20px 80px;
  }
  .hero-content {
    max-width: 720px;
  }
}
</style>
