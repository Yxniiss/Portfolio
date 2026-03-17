<script setup>
import { onMounted } from 'vue'
import Navbar from './components/Navbar.vue'
import Hero from './sections/Hero.vue'
import About from './sections/About.vue'
import Skills from './sections/Skills.vue'
import Experience from './sections/Experience.vue'
import Projects from './sections/Projects.vue'
import Availability from './sections/Availability.vue'
import Contact from './sections/Contact.vue'
import Footer from './sections/Footer.vue'

onMounted(() => {
  // Animation au scroll (Reveal effect)
  const observerOptions = {
    root: null,
    rootMargin: '0px',
    threshold: 0.15
  }

  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('active')
      }
    })
  }, observerOptions)

  document.querySelectorAll('.reveal').forEach(el => {
    observer.observe(el)
  })
})
</script>

<template>
  <div class="app-wrapper">
    <Navbar />
    
    <main>
      <Hero />
      <About />
      <Skills />
      <Experience />
      <Projects />
      <Availability />
      <Contact />
    </main>

    <Footer />
  </div>
</template>

<style>
@import './assets/main.css';

.app-wrapper {
  overflow-x: hidden;
}

main {
  position: relative;
  z-index: 1;
}
</style>
