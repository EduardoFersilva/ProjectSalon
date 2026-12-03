<template>
  <div class="main">
    <div class="content-left">
      <div class="content-header">
        <h2 class="text-title">Venha nos visitar</h2>
        <p class="text-description">
          Passe no salão ou fale com a gente. Atendemos de terça a sábado, na Chácara Santo Antônio.
        </p>
      </div>

      <div class="content-info">
        <ul class="content-list">
          <li v-for="item in info" :key="item.label" class="list-row">
            <span class="list-icon" aria-hidden="true">
              <component :is="item.icon" :size="22" :stroke-width="2" />
            </span>

            <div class="list-text">
              <span class="list-label">{{ item.label }}</span>
              <a v-if="item.href" class="list-value list-link" :href="item.href">{{ item.value }}</a>
              <span v-else class="list-value">{{ item.value }}</span>
            </div>
          </li>
        </ul>
      </div>
    </div>

    <div class="content-right">
      <div class="content-map">
        <iframe
            class="map"
            :src="mapUrl"
            title="Mapa do La Paz Hair Studio"
            loading="lazy"
            referrerpolicy="no-referrer-when-downgrade"
        ></iframe>
      </div>
    </div>
  </div>
</template>

<script>
import { MapPin, Clock, Phone, Mail } from 'lucide-vue-next'

export default {
  name: 'Address',

  data () {
    return {
      address: 'R. da Paz, 818, São Paulo',
      phone: '5511947200573',
      email: 'lapaz.studio@gmail.com'
    }
  },

  computed: {
    mapUrl () {
      return `https://www.google.com/maps?q=${encodeURIComponent(this.address)}&output=embed`
    },

    info () {
      return [
        {
          label: 'Endereço',
          value: 'R. da Paz, 818, Chácara Santo Antônio, São Paulo, SP, 04713-001',
          icon: MapPin
        },
        {
          label: 'Horário',
          value: 'Terça a sábado, das 9h às 18h',
          icon: Clock
        },
        {
          label: 'Telefone',
          value: '(11) 94720-0573',
          icon: Phone,
          href: `tel:+${this.phone}`
        },
        {
          label: 'E-mail',
          value: this.email,
          icon: Mail,
          href: `mailto:${this.email}`
        }
      ]
    }
  },

  methods: {
    openRoute () {
      const url = `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(this.address)}`
      window.open(url, '_blank', 'noopener')
    },

    call () {
      window.location.href = `tel:+${this.phone}`
    }
  }
}
</script>

<style src="./style.sass" scoped></style>