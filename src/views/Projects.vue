<script setup>
import SiteHeader from '../components/SiteHeader.vue'
import ProjectList from '../components/projects.vue'
</script>

<template>
  <div class="site-shell">
    <a class="skip-link" href="#main">Skip to content</a>
    <SiteHeader />

    <main id="main">
      <ProjectList />
    </main>

    <footer class="site-footer page-width">
      <a class="footer-brand" href="/">Jovel Luna<span>Building with intention.</span></a>
      <span>© {{ new Date().getFullYear() }} Jovel Christer Luna</span>
      <a href="#projects">Back to projects ↑</a>
    </footer>
  </div>
</template>