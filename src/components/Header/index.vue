<template>
  <header class="main" :class="{ 'is-scrolled': scrolled, 'is-menu-open': menuOpen }">
    <a class="logo-link" href="#topo" aria-label="La Paz Hair Studio, voltar ao topo" @click.prevent="goTop">
      <img class="logo" src="@/assets/lapaz_sem_fundo.png" alt="La Paz Hair Studio">
    </a>

    <nav id="menu-principal" class="nav" aria-label="Navegação principal">
      <ul class="menu">
        <li v-for="item in sections" :key="item.key">
          <a
              :href="`#${item.ids[0]}`"
              :class="{ 'is-active': active === item.key }"
              :aria-current="active === item.key ? 'true' : null"
              @click="goTo($event, item)"
          >{{ item.label }}</a>
        </li>
      </ul>

      <div class="status status--panel" :class="{ 'is-open': status.open }" role="status">
        <span class="status-dot" aria-hidden="true"></span>
        <span class="status-text">{{ status.text }}</span>
      </div>
    </nav>

    <div class="status status--bar" :class="{ 'is-open': status.open }" role="status">
      <span class="status-dot" aria-hidden="true"></span>
      <span class="status-text">{{ status.text }}</span>
    </div>

    <button
        ref="burger"
        class="burger"
        type="button"
        aria-controls="menu-principal"
        :aria-expanded="menuOpen ? 'true' : 'false'"
        :aria-label="menuOpen ? 'Fechar menu' : 'Abrir menu'"
        @click="toggleMenu"
    >
      <span></span>
      <span></span>
      <span></span>
    </button>

    <div class="backdrop" aria-hidden="true" @click="closeMenu"></div>
  </header>
</template>

<script>
const TIMEZONE = 'America/Sao_Paulo'
const OPEN_HOUR = 9
const CLOSE_HOUR = 18
const OPEN_DAYS = [2, 3, 4, 5, 6]
const DAY_NAMES = ['domingo', 'segunda', 'terça', 'quarta', 'quinta', 'sexta', 'sábado']
const WEEKDAYS = { Sun: 0, Mon: 1, Tue: 2, Wed: 3, Thu: 4, Fri: 5, Sat: 6 }

const MOBILE_BREAKPOINT = 900

const SECTIONS = [
  { key: 'agendar', label: 'Agendar', ids: ['agendar'] },
  { key: 'trabalhos', label: 'Trabalhos', ids: ['trabalhos', 'grisalhos'] },
  { key: 'noivas', label: 'Noivas', ids: ['noivas'] },
  { key: 'equipe', label: 'Equipe', ids: ['equipe'] },
  { key: 'visite', label: 'Visite', ids: ['visite'] }
]

export default {
  name: 'Header',

  data () {
    return {
      sections: SECTIONS,
      active: null,
      scrolled: false,
      menuOpen: false,
      now: new Date(),
      timer: null,
      ticking: false
    }
  },

  computed: {
    status () {
      const { day, hour } = this.saoPauloTime(this.now)
      const isOpenDay = OPEN_DAYS.includes(day)

      if (isOpenDay && hour >= OPEN_HOUR && hour < CLOSE_HOUR) {
        return { open: true, text: `Aberto agora · até ${CLOSE_HOUR}h` }
      }

      if (isOpenDay && hour < OPEN_HOUR) {
        return { open: false, text: `Fechado · abre hoje às ${OPEN_HOUR}h` }
      }

      let offset = 1
      while (!OPEN_DAYS.includes((day + offset) % 7)) offset++
      const label = offset === 1 ? 'amanhã' : DAY_NAMES[(day + offset) % 7]

      return { open: false, text: `Fechado · abre ${label} às ${OPEN_HOUR}h` }
    }
  },

  mounted () {
    this.timer = setInterval(() => {
      this.now = new Date()
    }, 60000)

    window.addEventListener('scroll', this.onScroll, { passive: true })
    window.addEventListener('resize', this.onResize)
    window.addEventListener('keydown', this.onKeydown)

    this.updateActive()

    if ('scrollRestoration' in window.history) {
      window.history.scrollRestoration = 'manual'
    }

    if (window.location.hash) {
      const hash = window.location.hash.slice(1)
      const item = SECTIONS.find(s => s.ids.includes(hash))
      if (item) setTimeout(() => this.scrollToItem(item, false), 150)
    } else {
      window.scrollTo(0, 0)
    }
  },

  beforeUnmount () {
    clearInterval(this.timer)
    window.removeEventListener('scroll', this.onScroll)
    window.removeEventListener('resize', this.onResize)
    window.removeEventListener('keydown', this.onKeydown)
    document.body.style.overflow = ''
  },

  methods: {
    saoPauloTime (date) {
      const parts = new Intl.DateTimeFormat('en-US', {
        timeZone: TIMEZONE,
        weekday: 'short',
        hour: 'numeric',
        hourCycle: 'h23'
      }).formatToParts(date)

      const get = type => parts.find(part => part.type === type).value

      return {
        day: WEEKDAYS[get('weekday')],
        hour: Number(get('hour'))
      }
    },
    setMenu (open) {
      this.menuOpen = open
      document.body.style.overflow = open ? 'hidden' : ''
    },

    toggleMenu () {
      this.setMenu(!this.menuOpen)
    },

    closeMenu () {
      if (this.menuOpen) this.setMenu(false)
    },

    findSection (item) {
      for (const id of item.ids) {
        const el = document.getElementById(id)
        if (el) return el
      }
      return null
    },

    headerHeight () {
      return this.$el ? this.$el.offsetHeight : 0
    },

    scrollToItem (item, smooth = true) {
      const el = this.findSection(item)
      if (!el) return false

      const top = el.getBoundingClientRect().top + window.scrollY - this.headerHeight()
      window.scrollTo({ top: Math.max(top, 0), behavior: smooth ? 'smooth' : 'auto' })
      this.active = item.key
      return true
    },

    goTo (event, item) {
      this.closeMenu()
      if (this.findSection(item)) {
        event.preventDefault()
        this.scrollToItem(item)
      }
    },

    goTop () {
      this.closeMenu()
      window.scrollTo({ top: 0, behavior: 'smooth' })
      window.history.replaceState(null, '', window.location.pathname + window.location.search)
      this.active = null
    },

    onScroll () {
      if (this.ticking) return
      this.ticking = true
      window.requestAnimationFrame(() => {
        this.updateActive()
        this.ticking = false
      })
    },

    onResize () {
      if (window.innerWidth > MOBILE_BREAKPOINT) this.closeMenu()
    },

    onKeydown (event) {
      if (event.key === 'Escape' && this.menuOpen) {
        this.setMenu(false)
        if (this.$refs.burger) this.$refs.burger.focus()
      }
    },

    updateActive () {
      this.scrolled = window.scrollY > 8

      const line = this.headerHeight() + window.innerHeight * 0.3
      const atBottom = window.innerHeight + window.scrollY >= document.documentElement.scrollHeight - 4
      let current = null

      for (const item of SECTIONS) {
        const el = this.findSection(item)
        if (el && el.getBoundingClientRect().top <= line) current = item.key
      }

      this.active = atBottom ? SECTIONS[SECTIONS.length - 1].key : current
    }
  }
}
</script>

<style src="./style.sass" scoped></style>