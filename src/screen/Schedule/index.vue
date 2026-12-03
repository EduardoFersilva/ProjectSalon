<template>
  <div class="main">
    <div class="content-info">
      <h1 class="text-title">Agende sem esperar resposta <br/> de formulário</h1>
      <p class="text-description">
        Marque o que você quer fazer. Abrimos o WhatsApp do salão com a mensagem pronta, é só enviar.
      </p>

      <div class="content-photo">
        <img class="photo" src="@/assets/salao-2.jpg" alt="Espaço do salão La Paz Hair Studio">
      </div>
    </div>

    <div class="content-form">
      <div class="form-group">
        <label class="form-label">Serviços</label>
        <div class="content-chips">
          <button
              v-for="service in services"
              :key="service"
              class="chip"
              :class="{ selected: selected.includes(service) }"
              type="button"
              @click="toggleService(service)"
          >
            {{ service }}
          </button>
        </div>
      </div>

      <div class="form-group">
        <label class="form-label" for="name">Seu nome</label>
        <input
            id="name"
            v-model="name"
            class="form-input"
            type="text"
            autocomplete="given-name"
            placeholder="Como podemos te chamar?"
        >
      </div>

      <div class="form-group">
        <label id="period-label" class="form-label">Melhor período</label>

        <div class="select">
          <button
              class="select-trigger"
              :class="{ open: periodOpen }"
              type="button"
              aria-haspopup="listbox"
              aria-labelledby="period-label"
              :aria-expanded="periodOpen"
              @click="periodOpen = !periodOpen"
              @blur="periodOpen = false"
              @keydown.esc="periodOpen = false"
              @keydown.down.prevent="movePeriod(1)"
              @keydown.up.prevent="movePeriod(-1)"
          >
            <span>{{ period }}</span>
            <svg class="arrow" viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
              <path fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" d="M6 9l6 6 6-6" />
            </svg>
          </button>

          <transition name="dropdown">
            <ul v-if="periodOpen" class="select-list" role="listbox" aria-labelledby="period-label">
              <li
                  v-for="option in periods"
                  :key="option"
                  class="select-option"
                  :class="{ active: option === period }"
                  role="option"
                  :aria-selected="option === period"
                  @mousedown.prevent="selectPeriod(option)"
              >
                <span>{{ option }}</span>
                <svg v-if="option === period" class="check" viewBox="0 0 24 24" width="18" height="18" aria-hidden="true">
                  <path fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" d="M5 12l5 5 9-10" />
                </svg>
              </li>
            </ul>
          </transition>
        </div>
      </div>

      <button class="btn-whatsapp" type="button" @click="send">
        Agendar pelo WhatsApp
      </button>
      <p class="form-hint">Você vai para o WhatsApp do salão com a mensagem já pronta.</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Schedule',

  data () {
    return {
      whatsapp: '5511948852290',
      services: ['Corte de cabelo', 'Coloração', 'Grisalhos', 'Maquiagem', 'Unhas', 'Hidratação'],
      selected: [],
      name: '',
      periods: ['Manhã', 'Tarde', 'Tanto faz'],
      period: 'Manhã',
      periodOpen: false
    }
  },

  methods: {
    toggleService (service) {
      const index = this.selected.indexOf(service)
      if (index >= 0) this.selected.splice(index, 1)
      else this.selected.push(service)
    },

    selectPeriod (option) {
      this.period = option
      this.periodOpen = false
    },

    movePeriod (step) {
      const index = this.periods.indexOf(this.period) + step
      if (index >= 0 && index < this.periods.length) this.period = this.periods[index]
    },

    joinList (items) {
      if (items.length <= 1) return items.join('')
      return `${items.slice(0, -1).join(', ')} e ${items[items.length - 1]}`
    },

    send () {
      const name = this.name.trim()
      const services = this.selected.map(service => `*${service.toLocaleUpperCase('pt-BR')}*`)

      const intro = name
          ? `Oi, La Paz! Tudo bem? Aqui é o(a) ${name}.`
          : 'Oi, La Paz! Tudo bem?'

      const want = services.length
          ? `Gostaria de agendar um horário para ${this.joinList(services)}.`
          : 'Gostaria de agendar um horário.'

      const when = {
        'Manhã': 'Prefiro de manhã.',
        'Tarde': 'Prefiro à tarde.',
        'Tanto faz': 'Tenho flexibilidade de horário.'
      }[this.period]

      const message = `${intro}\n${want}\n${when}\nVocês têm algum horário disponível?`
      window.open(`https://wa.me/${this.whatsapp}?text=${encodeURIComponent(message)}`, '_blank', 'noopener,noreferrer')
    }
  }
}
</script>

<style src="./style.sass" scoped></style>