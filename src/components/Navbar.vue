<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const isMenuOpen = ref(false)

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <nav :class="['navbar', { 'navbar-scrolled': isScrolled }]">
    <div class="nav-container">
      <a href="#" class="nav-logo" @click="closeMenu">Yanis Drif<span>.</span></a>
      
      <button class="nav-toggle" @click="toggleMenu" aria-label="Toggle menu">
        <span :class="{ 'active': isMenuOpen }"></span>
      </button>

      <ul :class="['nav-links', { 'nav-open': isMenuOpen }]">
        <li><a href="#about" @click="closeMenu">À propos</a></li>
        <li><a href="#skills" @click="closeMenu">Compétences</a></li>
        <li><a href="#experience" @click="closeMenu">Parcours</a></li>
        <li><a href="#projects" @click="closeMenu">Projets</a></li>
        <li><a href="#contact" @click="closeMenu" class="btn btn-primary nav-btn">Contact</a></li>
      </ul>
    </div>
  </nav>
</template>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  padding: 25px 0;
  z-index: 1000;
  transition: var(--transition);
}

.navbar-scrolled {
  padding: 15px 0;
  background-color: rgba(249, 249, 251, 0.95);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--border-color);
}

.nav-container {
  max-width: var(--max-width);
  margin: 0 auto;
  padding: 0 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.nav-logo {
  font-size: 1.5rem;
  font-weight: 800;
  letter-spacing: -1px;
}

.nav-logo span {
  color: var(--accent-color);
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 40px;
}

.nav-links a {
  font-weight: 500;
  font-size: 0.95rem;
  color: var(--text-secondary);
}

.nav-links a:hover {
  color: var(--text-primary);
}

.nav-btn {
  padding: 8px 20px;
  color: var(--white) !important;
}

.nav-toggle {
  display: none;
  background: none;
  border: none;
  cursor: pointer;
  width: 30px;
  height: 20px;
  position: relative;
}

.nav-toggle span {
  display: block;
  width: 100%;
  height: 2px;
  background-color: var(--text-primary);
  transition: var(--transition);
}

.nav-toggle span::before,
.nav-toggle span::after {
  content: '';
  position: absolute;
  width: 100%;
  height: 2px;
  background-color: var(--text-primary);
  transition: var(--transition);
}

.nav-toggle span::before { top: 0; }
.nav-toggle span::after { bottom: 0; }

.nav-toggle span.active { background-color: transparent; }
.nav-toggle span.active::before { transform: rotate(45deg); top: 9px; }
.nav-toggle span.active::after { transform: rotate(-45deg); bottom: 9px; }

@media (max-width: 768px) {
  .nav-toggle { display: block; }

  .nav-links {
    position: fixed;
    top: 0;
    right: -100%;
    width: 80%;
    height: 100vh;
    background-color: var(--white);
    flex-direction: column;
    justify-content: center;
    transition: var(--transition);
    box-shadow: -10px 0 30px rgba(0, 0, 0, 0.05);
  }

  .nav-links.nav-open {
    right: 0;
  }

  .nav-btn {
    margin-top: 20px;
  }
}
</style>
