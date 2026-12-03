<template>
  <footer class="main">
    <div class="content-text">
      <span class="text-copy">© {{ year }} La Paz Hair Studio. Todos os direitos reservados.</span>
      <span class="text-copy">Chácara Santo Antônio, São Paulo - SP</span>
    </div>

    <div class="content-social">
      <a
          class="social-link"
          :href="instagram"
          target="_blank"
          rel="noopener"
          aria-label="Instagram"
      >
        <Instagram :size="20" :stroke-width="2" />
      </a>
      <a
          class="social-link"
          :href="`https://wa.me/${phone}`"
          target="_blank"
          rel="noopener"
          aria-label="WhatsApp"
      >
        <svg
            class="icon-whatsapp"
            viewBox="0 0 24 24"
            width="20"
            height="20"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
            aria-hidden="true"
        >
          <path d="M3 21l1.65-3.8a9 9 0 1 1 3.4 2.9L3 21" />
          <path d="M9 10a.5.5 0 0 0 1 0V9a.5.5 0 0 0-1 0v1a5 5 0 0 0 5 5h1a.5.5 0 0 0 0-1h-1a.5.5 0 0 0 0 1" />
        </svg>
      </a>
    </div>
  </footer>
</template>

<script>
import { Instagram } from 'lucide-vue-next'

export default {
  name: 'Footer',

  components: { Instagram },

  data () {
    return {
      phone: '5511948852290',
      instagram: 'https://www.instagram.com/lapazhairstudio/'
    }
  },

  computed: {
    year () {
      return new Date().getFullYear()
    }
  }
}
</script>

<style src="./style.sass" scoped></style>