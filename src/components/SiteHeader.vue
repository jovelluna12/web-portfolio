<script setup>
import { ref } from 'vue'

const menuOpen = ref(false)

const closeMenu = () => {
  menuOpen.value = false
}
</script>

<template>
  <header class="site-header">
    <RouterLink class="brand" :to="{ name: 'home', hash: '#top' }" aria-label="Jovel Luna, home" @click="closeMenu">
      <span class="brand-mark">JL</span>
      <span class="brand-name">Jovel Luna<span>Full stack developer</span></span>
    </RouterLink>

    <button
      class="menu-toggle"
      type="button"
      :aria-expanded="menuOpen"
      aria-controls="primary-navigation"
      :aria-label="menuOpen ? 'Close navigation menu' : 'Open navigation menu'"
      @click="menuOpen = !menuOpen"
    >
      <span></span>
      <span></span>
    </button>

    <nav id="primary-navigation" class="primary-navigation" :class="{ 'is-open': menuOpen }" aria-label="Main navigation">
      <RouterLink :to="{ name: 'home', hash: '#about' }" @click="closeMenu">About</RouterLink>
      <RouterLink :to="{ name: 'home', hash: '#work' }" @click="closeMenu">Selected work</RouterLink>
      <RouterLink :to="{ name: 'projects' }" @click="closeMenu">All projects</RouterLink>
      <RouterLink :to="{ name: 'home', hash: '#approach' }" @click="closeMenu">How I work</RouterLink>
      <RouterLink class="nav-contact" :to="{ name: 'home', hash: '#contact' }" @click="closeMenu">Let’s talk <span aria-hidden="true">↗</span></RouterLink>
    </nav>
  </header>
</template>
