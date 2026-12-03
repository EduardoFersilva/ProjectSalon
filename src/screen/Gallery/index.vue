<template>
  <div class="main">
    <div class="content-header">
      <div class="content-text">
        <h2 class="text-title">Nossos trabalhos</h2>
        <p class="text-description">
          Penteados, cores, maquiagens e muito mais. Veja alguns resultados e acompanhe o dia a dia no Instagram.
        </p>
      </div>

      <button class="btn-instagram" type="button" @click="openInstagram">Ver mais no Instagram</button>
    </div>

    <div
        class="content-grid"
        @pointerdown="onPointerDown"
        @pointerup="onPointerUp"
        @pointercancel="onPointerCancel"
        @pointerleave="onPointerUp"
    >
      <div
          v-for="(image, index) in works"
          :key="index"
          class="work"
          :class="[`work-${index + 1}`, { active: index === current }]"
      >
        <img v-if="image" class="photo" draggable="false" :src="image" :alt="`Trabalho ${index + 1} - La Paz Hair Studio`">
        <span v-else class="photo-label">Foto do trabalho</span>

        <div v-if="index === 2" class="posts-card">
          <strong class="posts-title">+900 publicações</strong>
          <span class="posts-text">no Instagram @{{ instagram }}</span>
        </div>
      </div>

      <div class="content-dots">
        <button
            v-for="(image, index) in works"
            :key="index"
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
import photo1 from '@/assets/foto1.jpg'
import photo2 from '@/assets/foto2.jpg'
import photo3 from '@/assets/foto3.jpg'

export default {
  name: 'Gallery',

  data () {
    return {
      instagram: 'lapazhairstudio',
      works: [photo1, photo2, photo3],
      current: 0,
      timer: null,
      dragStartX: null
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
      this.current = (this.current + 1) % this.works.length
    },

    prev () {
      this.current = (this.current - 1 + this.works.length) % this.works.length
    },

    onPointerDown (event) {
      if (event.target.closest('.dot')) return
      if (window.matchMedia('(max-width: 600px)').matches === false) return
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

    openInstagram () {
      window.open(`https://www.instagram.com/${this.instagram}/`, '_blank', 'noopener')
    }
  }
}
</script>

<style src="./style.sass" scoped></style>