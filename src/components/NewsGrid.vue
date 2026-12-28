<script setup>
const sections = [
  {
    id: 'mercado',
    title: 'Mercado',
    items: [
      { title: 'Bolsas de Nova York operam mistas antes de dados de inflação', source: 'Reuters', time: '2h atrás' },
      { title: 'Petróleo Brent cai com preocupação sobre demanda na China', source: 'Bloomberg', time: '4h atrás' },
      { title: 'Dólar recua frente ao real após indicadores dos EUA', source: 'Valor', time: '6h atrás' },
    ],
  },
  {
    id: 'acoes',
    title: 'Ações',
    items: [
      { title: 'Vale (VALE3) rebaixa projeção de produção de minério de ferro', source: 'Valor', time: '3h atrás' },
      { title: 'Petrobras (PETR4) anuncia novo conselho de administração', source: 'Broadcast', time: '5h atrás' },
      { title: 'Magazine Luiza (MGLU3) fecha parceria com fintech', source: 'CNN Brasil', time: '8h atrás' },
    ],
  },
  {
    id: 'cripto',
    title: 'Criptomoedas',
    items: [
      { title: 'Bitcoin testa máxima de US$ 73 mil com entradas em ETFs', source: 'CoinDesk', time: '1h atrás' },
      { title: 'Ethereum sobe com expectativa de atualização da rede', source: 'CoinTelegraph', time: '7h atrás' },
    ],
  },
  {
    id: 'economia',
    title: 'Economia',
    items: [
      { title: 'Copom mantém Selic em 10,50% ao ano', source: 'Banco Central', time: '12h atrás' },
      { title: 'IBGE: IPCA de julho desacelera para 0,21%', source: 'IBGE', time: '1d atrás' },
    ],
  },
]
</script>

<template>
  <div class="news-grid">
    <section v-for="section in sections" :key="section.id" class="news-section">
      <h2 class="section-title" :id="section.id">{{ section.title }}</h2>
      <div class="grid">
        <article v-for="item in section.items" :key="item.title" class="news-card">
          <div class="news-card-body">
            <span class="news-source">{{ item.source }}</span>
            <h3 class="news-title">{{ item.title }}</h3>
            <time class="news-time">{{ item.time }}</time>
          </div>
        </article>
      </div>
    </section>
  </div>
</template>

<style scoped>
.news-grid {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px 80px;
}
.section-title {
  font-size: 1.5rem;
  font-weight: 800;
  color: #0b1120;
  margin: 0 0 18px;
  padding-bottom: 10px;
  border-bottom: 3px solid #15803d;
  display: inline-block;
}
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
}
.news-card {
  display: flex;
  flex-direction: column;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  padding: 18px;
  background: #ffffff;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}
.news-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.06);
  border-color: #15803d;
}
.news-source {
  font-size: 0.75rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: #15803d;
  margin-bottom: 8px;
  display: block;
}
.news-title {
  font-size: 1.05rem;
  font-weight: 700;
  line-height: 1.35;
  color: #0b1120;
  margin: 0 0 8px;
}
.news-time {
  font-size: 0.85rem;
  color: #64748b;
  margin-top: auto;
}
@media (max-width: 480px) {
  .grid {
    grid-template-columns: 1fr;
  }
}
</style>
