<template>
  <div class="main">
    <div class="content-info">
      <h1 class="text-address">Chácara Santo Antônio · São Paulo</h1>
      <h2 class="text-main">
        Cuidado especial para<br class="br-title">
        o seu <span>cabelo & beleza</span>
      </h2>
      <p class="text-description">
        Cortes, coloração, grisalhos, penteados, maquiagem, unhas e <br class="br-desc"> noivas em um ambiente acolhedor, com a equipe La Paz.
      </p>
      <div class="content-buttons">
        <button class="btn-schedule" type="button" @click="openWhatsapp">Agendar horário</button>
        <button class="btn-instagram" type="button" @click="openInstagram">Ver o Instagram</button>
      </div>

      <div class="content-proof">
        <div class="proof-item">
          <strong class="proof-value">5,7 mil</strong>
          <span class="proof-label">seguidores no Instagram</span>
        </div>

        <span class="proof-divider"></span>

        <div class="proof-item">
          <span class="proof-stars" aria-label="5 estrelas">★★★★★</span>
          <span class="proof-label">4,8 · 51 avaliações no Google</span>
        </div>
      </div>
    </div>

    <div class="content-photo">
      <img class="photo" src="../../assets/salao.jpg" alt="Interior do salão La Paz Hair Studio">

      <div class="hours-card">
        <strong class="hours-title">Terça a sábado</strong>
        <span class="hours-text">Das 9h às 18h</span>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Hero',
  methods: {
    openWhatsapp() {
      const phone = '5511948852290'
      const message = 'Olá! Gostaria de agendar um horário no La Paz.'
      window.open(`https://wa.me/${phone}?text=${encodeURIComponent(message)}`, '_blank', 'noopener,noreferrer')
    },
    openInstagram() {
      window.open('https://www.instagram.com/lapazhairstudio/', '_blank', 'noopener,noreferrer')
    }
  }
}
</script>

<style src="./style.sass" scoped></style>