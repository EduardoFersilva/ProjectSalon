<template>
  <div class="main">
    <div class="content-info">
      <h2 class="text-title">Seu casamento, do cabelo <br/> à maquiagem</h2>
      <p class="text-description">
        Cabelo, maquiagem e penteado para a noiva. Conte a data do casamento e retornamos com disponibilidade e orçamento.
      </p>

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
        <label class="form-label" for="wedding-date">Data do casamento</label>
        <div class="date-field">
          <input
              id="wedding-date"
              v-model="date"
              class="form-input"
              :class="{ 'is-empty': !date }"
              type="date"
              :min="today"
          >
          <span v-if="!date" class="date-placeholder">Selecione a data</span>
        </div>
      </div>

      <button class="btn-whatsapp" type="button" @click="send">Pedir orçamento de noiva</button>
    </div>
    <div
        class="content-photo"
        @pointerdown="onPointerDown"
        @pointerup="onPointerUp"
        @pointercancel="onPointerCancel"
        @pointerleave="onPointerUp"
    >
      <img
          v-for="(image, index) in images"
          :key="image"
          class="photo"
          draggable="false"
          :class="{ active: index === current }"
          :src="image"
          :alt="`Noiva ${index + 1} - La Paz Hair Studio`"
      >

      <div class="content-dots">
        <button
            v-for="(image, index) in images"
            :key="image"
            class="dot"
            :class="{ active: index === current }"
            type="button"
            :aria-label="`Ver foto ${index + 1}`"
            @click="goTo(index)"
        ></button>
      </div>
    </div>
  </div>
</template>

<script>
import bride1 from '@/assets/noiva-1.jpg'
import bride2 from '@/assets/noiva-2.jpg'
import bride3 from '@/assets/noiva-3.jpg'

export default {
  name: 'Brides',

  data () {
    return {
      whatsapp: '5511948852290',
      name: '',
      date: '',
      images: [bride1, bride2, bride3],
      current: 0,
      timer: null,
      dragStartX: null
    }
  },

  computed: {
    today () {
      return new Date().toISOString().split('T')[0]
    }
  },

  mounted () {
    this.startTimer()
  },

  beforeUnmount () {
    this.stopTimer()
  },

  methods: {
    startTimer () {
      this.stopTimer()
      this.timer = setInterval(this.next, 8000)
    },

    stopTimer () {
      clearInterval(this.timer)
    },

    next () {
      this.current = (this.current + 1) % this.images.length
    },

    prev () {
      this.current = (this.current - 1 + this.images.length) % this.images.length
    },

    onPointerDown (event) {
      if (event.target.closest('.dot')) return
      this.dragStartX = event.clientX
      this.stopTimer()
    },

    onPointerUp (event) {
      if (this.dragStartX === null) return
      const distance = event.clientX - this.dragStartX
      this.dragStartX = null

      if (Math.abs(distance) > 40) {
        distance < 0 ? this.next() : this.prev()
      }
      this.startTimer()
    },

    onPointerCancel () {
      if (this.dragStartX === null) return
      this.dragStartX = null
      this.startTimer()
    },

    goTo (index) {
      this.current = index
      this.startTimer()
    },

    send () {
      const name = this.name.trim()
      const intro = name ? `Olá, La Paz! Aqui é o(a) ${name}.` : 'Olá, La Paz!'
      const when = this.date ? ` em ${this.date.split('-').reverse().join('/')}` : ''
      const message = `${intro} Vou me casar${when} e gostaria de um orçamento de cabelo e maquiagem de noiva.`
      window.open(`https://wa.me/${this.whatsapp}?text=${encodeURIComponent(message)}`, '_blank', 'noopener')
    }
  }
}
</script>

<style src="./style.sass" scoped></style>