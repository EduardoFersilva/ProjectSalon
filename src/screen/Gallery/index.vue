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

    <div class="content-grid">
      <div
          v-for="(image, index) in works"
          :key="index"
          class="work"
          :class="`work-${index + 1}`"
      >
        <img v-if="image" class="photo" :src="image" :alt="`Trabalho ${index + 1} - La Paz Hair Studio`">
        <span v-else class="photo-label">Foto do trabalho</span>

        <div v-if="index === 2" class="posts-card">
          <strong class="posts-title">+900 publicações</strong>
          <span class="posts-text">no Instagram @{{ instagram }}</span>
        </div>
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
      works: [photo1, photo2, photo3]
    }
  },

  methods: {
    openInstagram () {
      window.open(`https://www.instagram.com/${this.instagram}/`, '_blank', 'noopener')
    }
  }
}
</script>

<style src="./style.sass" scoped></style>