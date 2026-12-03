<template>
  <Header/>
  <Hero id="topo"/>
  <Schedule id="agendar"/>
  <Gallery id="trabalhos"/>
  <Brides id="noivas"/>
  <Team id="equipe"/>
  <Address id="visite"/>
  <Footer/>
</template>

<script setup>
import Header from '@/components/Header/index.vue'
import Hero from '@/screen/Hero/index.vue'
import Schedule from '@/screen/Schedule/index.vue'
import Gallery from '@/screen/Gallery/index.vue'
import Brides from '@/screen/Brides/index.vue'
import Team from '@/screen/Team/Index.vue'
import Address from '@/screen/Address/index.vue'
import FloatingButton from '@/components/FloatingButton/index.vue'
import Footer from '@/components/Footer/index.vue'
</script>