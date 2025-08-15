<template>
  <div id="app">
    <NavigationBar />
    <CursorFollow />
    <HeroSection />
    <ServicesSection />
    <PortfolioSection />
    <AboutSection />
    <ContactSection />
    <!-- Other sections will go here -->
  </div>
</template>

<script setup>
import AboutSection from './components/AboutSection.vue';
import ContactSection from './components/ContactSection.vue';
import CursorFollow from './components/CursorFollow.vue'
import HeroSection from './components/HeroSection.vue'
import NavigationBar from './components/NavigationBar.vue';
import PortfolioSection from './components/PortfolioSection.vue';
import ServicesSection from './components/ServicesSection.vue';
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap');

:root {
  --deep-purple: #6B46C1;
  --bright-purple: #A855F7;
  --magenta: #EC4899;
  --lavender: #E9D5FF;
  --black: #0a0a0a;
  --cream: #fefce8;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', sans-serif;
  background: linear-gradient(135deg, var(--black) 0%, #1a1a1a 100%);
  color: var(--cream);
  overflow-x: hidden;
}

#app {
  min-height: 100vh;
}
</style>
