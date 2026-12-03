<template>
  <button class="main" type="button" @click="goToSchedule">
    Agendar pelo WhatsApp
  </button>
</template>

<script>
export default {
  name: 'FloatingButton',

  methods: {
    goToSchedule () {
      document.getElementById('agendar')?.scrollIntoView({ behavior: 'smooth' })
    }
  }
}
</script>

<style src="./style.sass" scoped></style>